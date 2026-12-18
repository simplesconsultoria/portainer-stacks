# Plone (zodb-pgjsonb + Postgres + S3 blobs) — Portainer template

Two-service Plone 6 stack (Volto frontend + Plone backend) with the ZODB
in an **externally-managed Postgres** through
[zodb-pgjsonb](https://github.com/bluedynamics/zodb-pgjsonb), and large
blobs in an **S3-compatible bucket** (Cloudflare R2 on our cluster).
Neither the database nor the bucket is part of this stack — provision
them separately and pass connection details as env vars.

It pairs with [plone.pgcatalog](https://github.com/bluedynamics/plone-pgcatalog),
which keeps the catalog in the same database. That is a choice of the
backend image and the site, not of this template: the template only
configures the storage.

## Services

| Service    | Replicas      | Public      | Notes                                                |
|------------|---------------|-------------|------------------------------------------------------|
| `backend`  | configurable  | via Traefik | Plone backend, zodb-pgjsonb client. Scales freely.   |
| `frontend` | configurable  | via Traefik | Volto SSR.                                           |

As with `plone-relstorage`, the backend **can** scale: zodb-pgjsonb
supports concurrent ZODB clients backed by Postgres, so multiple
replicas stay consistent, and there is no single-replica storage
service constraining write throughput.

## Storage layout

**No volumes are mounted.** Objects are stored as JSONB in Postgres.
Blobs up to `S3_BLOB_THRESHOLD` (default `100KB`) are stored in Postgres
too; larger ones go to the bucket. Each backend container keeps a local
cache of bucket blobs in `/data/blobcache` (`S3_BLOB_CACHE_SIZE`, default
`1GB`), lost when the task is replaced.

So the site's data lives in **two places**, and both need backing up:
the database (which holds every object and the small blobs) and the
bucket.

There is no NFS folder to provision. The companion tasks are
**provisioning the Postgres database and role**, and **the bucket and a
key scoped to it**; both are out of scope here.

## Database prerequisites

Before deploying, the operator must have:

1. A reachable Postgres instance, version **15 or later** (zodb-pgjsonb
   and plone.pgcatalog both require it).
2. A database (`${DB_NAME}`) and a role (`${DB_USERNAME}`) for this
   site. The two are separate vars so you can run against managed
   Postgres setups where the role name differs from the database name;
   when they match, just set both to the same value.
3. Network access from the Swarm `app` nodes to the Postgres host on
   the configured port.
4. The `databases` overlay network (external, attachable). The backend
   joins it alongside `public`, so `DB_HOST` can be a Swarm service on
   it, such as `postgres_postgres` for the PostgreSQL stack that
   `cluster_playbook` runs on the database node (which also creates the
   network, through its `mysql` stack). A server outside the Swarm, such
   as a managed cluster, is still reached the usual way; the network
   only has to exist.
5. The role must own the database, or at least be allowed to create
   tables in it: zodb-pgjsonb creates its schema on first boot.

## Bucket prerequisites

1. An S3-compatible bucket (`${S3_BUCKET_NAME}`). For Cloudflare R2, the
   endpoint is `https://<account id>.r2.cloudflarestorage.com`, without
   the bucket, and the region is `auto`.
2. A key (`${S3_ACCESS_KEY}` / `${S3_SECRET_KEY}`) with object read and
   write on that bucket, and nothing else.
3. Outbound HTTPS from the Swarm `app` nodes to the endpoint.

If any of the endpoint, bucket or keys is empty, the backend
entrypoint prints which one is missing (keys are reported as set or
missing, never printed) and exits.

## Environment variables

Set per-deployment via the Portainer App Templates form. Required = no
sensible default; the deployment will fail or misbehave without it.

### Stack identity & placement

| Variable                  | Required | Default | Description                                                                                              |
|---------------------------|:--------:|---------|----------------------------------------------------------------------------------------------------------|
| `STACK_NAME`              | yes      | —       | Portainer stack name. Used to address the backend internally (`${STACK_NAME}_backend`).                  |
| `STACK_PREFIX`            | yes      | —       | Short prefix for Traefik resource names (services/middlewares/routers). Keep it unique per stack.        |
| `STACK_ENV`               | yes      | —       | Target environment label. Swarm placement constraint `node.labels.env` (e.g. `staging`, `production`).   |
| `SITE_ID`                 | no       | `Plone` | Plone site path segment. Used by Volto's API path and the backend VHM rewrites.                          |
| `STACK_FRONTEND_REPLICAS` | no       | `1`     | Number of frontend (Volto) replicas.                                                                     |
| `STACK_FRONTEND_TYPE`     | no       | `app`   | Swarm placement constraint `node.labels.type` for the frontend.                                          |
| `STACK_BACKEND_REPLICAS`  | no       | `1`     | Number of backend replicas. Scale freely — zodb-pgjsonb handles concurrency.                             |
| `STACK_BACKEND_TYPE`      | no       | `app`   | Swarm placement constraint `node.labels.type` for the backend.                                           |

### Images

| Variable              | Required | Default                          | Description                                                                                  |
|-----------------------|:--------:|----------------------------------|----------------------------------------------------------------------------------------------|
| `IMAGE_FRONTEND`      | yes      | —                                | Volto frontend image (e.g. `plone/plone-frontend` or a per-tenant build).                    |
| `IMAGE_FRONTEND_TAG`  | no       | `latest`                         | Frontend image tag. **Pin in production.**                                                   |
| `FRONTEND_ENTRYPOINT` | no       | `pnpm`                           | Launcher the frontend wrapper exec's (`exec <FRONTEND_ENTRYPOINT> <FRONTEND_COMMAND>`). The Volto image has no entrypoint script, so it defaults to `pnpm`. Override for a non-pnpm launcher (e.g. `node`) or a custom entrypoint. |
| `FRONTEND_COMMAND`    | no       | `start:prod`                     | Args passed to the launcher (`exec <FRONTEND_ENTRYPOINT> <FRONTEND_COMMAND>`). With the default `pnpm` launcher this is a pnpm script; `start:prod` serves the production SSR build. |
| `IMAGE_BACKEND`       | yes      | —                                | Plone backend image. Must include `zodb-pgjsonb[s3]`, and an entrypoint that selects its configuration from `ZODB_PGJSONB_*` (Plone server images do). |
| `IMAGE_BACKEND_TAG`   | no       | `latest`                         | Backend image tag. **Pin in production.**                                                    |
| `BACKEND_COMMAND`     | no       | `start`                          | Command passed to the backend image's `/app/docker-entrypoint.sh`. Override only for images whose CMD differs from upstream Plone. |

> **Why these launch-override vars exist.** Each service uses an
> `entrypoint:` wrapper to source a Swarm-config `.env` file before
> launching. The backend then `exec`s its image's native entrypoint
> (`/app/docker-entrypoint.sh`); the frontend (Volto) image ships no
> entrypoint script, so its wrapper `exec`s `${FRONTEND_ENTRYPOINT}`
> (default `pnpm`) directly. Defining `entrypoint:` clears any image
> `CMD`, so the launch command is reasserted via `command:` —
> `${BACKEND_COMMAND}` (default `start`) and `${FRONTEND_COMMAND}`
> (default `start:prod`, i.e. `pnpm start:prod`).

### Healthchecks

The frontend's `healthcheck:` is overridable; the backend uses whatever
the image ships. The default `FRONTEND_HEALTHCHECK_TEST=true` swaps any
healthcheck baked into the frontend image for the shell builtin `true`,
which always exits 0 — some Volto builds ship probes that fail during
boot and leave the task `unhealthy` indefinitely, which then stalls
`order: start-first` rolling updates. Swarm routing keys off task state
(running and not exited), not Docker health, so an always-pass probe is
functionally equivalent to disabling. Set a real probe only when you
know your frontend CMD binds fast enough that the check won't stall
updates during the wrapper's boot path.

> **Two Compose traps avoided here.** Picking the right syntax for an
> env-overridable `healthcheck.test` is deceptively easy:
>
> 1. **`test: NONE` doesn't disable.** Compose's disable form needs
>    the YAML *list* `["NONE"]`. A string-substituted `NONE` gets
>    normalized to `["CMD-SHELL", "NONE"]`, which runs the literal
>    command `NONE` and **fails every time** — leaving the task
>    `unhealthy`, the exact state we're trying to avoid.
> 2. **The interpolation must be quoted.** `test: ${X:-true}`
>    (unquoted) yields `test: true`, which YAML 1.2 parses as a
>    boolean — Compose/Portainer rejects the stack with `"healthcheck.test
>    must be a string"`. `docker compose config` hides the bug by
>    coercing the value back to a string in its output, so `make
>    validate` passes while a real deploy fails. Wrapping in double
>    quotes (`test: "${X:-true}"`) forces a YAML string scalar
>    regardless of what the substitution yields.

| Variable                    | Required | Default | Description                                                                                                                                |
|-----------------------------|:--------:|---------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `FRONTEND_HEALTHCHECK_TEST` | no       | `true`  | Compose `healthcheck.test` for the frontend, as a CMD-SHELL string. Default `true` always passes. Set to a real probe (e.g. `curl -fsS http://localhost:3000/`) only if needed. |

### Database (external Postgres)

| Variable        | Required | Default | Description                                                                                          |
|-----------------|:--------:|---------|------------------------------------------------------------------------------------------------------|
| `DB_HOST`       | yes      | —       | Postgres (15+) host reachable from the Swarm `app` nodes. May be a DNS name, an IP, or a service on the `databases` network. |
| `DB_PORT`       | no       | `5432`  | Postgres port.                                                                                       |
| `DB_NAME`       | yes      | —       | Postgres database name (`dbname` in the zodb-pgjsonb DSN).                                           |
| `DB_USERNAME`   | yes      | —       | Postgres role used to connect (`user` in the zodb-pgjsonb DSN). Often equal to `${DB_NAME}` but separable for managed Postgres setups. |
| `DB_PASSWORD`   | yes      | —       | Password for the `${DB_USERNAME}` role. **Secret** — never set as a default.                         |

### Blob bucket (S3-compatible)

Each variable feeds the `ZODB_PGJSONB_S3BLOBS_*` variable of the same
role, which the backend entrypoint reads. `ZODB_PGJSONB_S3BLOBS_ENABLED`
is always `true` in this template.

| Variable             | Required | Default  | Description                                                                                  |
|----------------------|:--------:|----------|----------------------------------------------------------------------------------------------|
| `S3_ENDPOINT_URL`    | yes      | —        | S3 API endpoint, with its scheme (`https://` means TLS). For R2: `https://<account id>.r2.cloudflarestorage.com`. |
| `S3_BUCKET_NAME`     | yes      | —        | Bucket for the blobs above the threshold.                                                    |
| `S3_ACCESS_KEY`      | yes      | —        | Access key id, scoped to the bucket. **Secret** — never set as a default.                    |
| `S3_SECRET_KEY`      | yes      | —        | Secret access key. **Secret** — never set as a default.                                      |
| `S3_REGION`          | no       | `auto`   | Bucket region. R2 uses `auto`.                                                               |
| `S3_PREFIX`          | no       | (empty)  | Key prefix inside the bucket, to share one bucket between sites.                             |
| `S3_BLOB_THRESHOLD`  | no       | `100KB`  | Blobs up to this size stay in Postgres; larger ones go to the bucket. `0` sends every blob to the bucket. |
| `S3_BLOB_CACHE_SIZE` | no       | `1GB`    | Per-container local cache of bucket blobs, in `/data/blobcache`.                             |

Other zodb-pgjsonb settings the entrypoint understands
(`ZODB_PGJSONB_HISTORY_PRESERVING`, default `false`;
`ZODB_PGJSONB_S3BLOBS_CACHE_DIR`) and server settings such as
`PLONE_CONCURRENCY` go in the backend Swarm config (below).

### Routing & TLS (Traefik)

| Variable                    | Required | Default         | Description                                                                                  |
|-----------------------------|:--------:|-----------------|----------------------------------------------------------------------------------------------|
| `DEPLOY_HOSTNAME`           | yes      | —               | Public hostname routed by Traefik. Used in routers and VHM rewrites.                         |
| `CERTRESOLVER`              | no       | `le-cloudflare` | Traefik certificate resolver name.                                                           |
| `FRONTEND_MIDDLEWARES`      | no       | `gzip`          | Comma-separated Traefik middlewares for the frontend route. Add `mw-<STACK_PREFIX>-auth` to gate the public site behind basic auth. |
| `BASIC_AUTH_USER`           | yes      | —               | Basic-auth user for the stack-wide `mw-${STACK_PREFIX}-auth` middleware (always applied to `/ClassicUI`; opt-in for the frontend via `FRONTEND_MIDDLEWARES`). |
| `BASIC_AUTH_PASSWORD_HASH`  | yes      | —               | Basic-auth password as an htpasswd-style hash. Never the plaintext password.                 |

### Service env overrides (Swarm configs)

Each service's entrypoint sources a `*.env` file mounted from a Swarm
**config** before launching, so config objects can inject arbitrary
environment variables (Plone tunables, zodb-pgjsonb settings,
frontend runtime config, etc.) without editing the compose file. The
config objects **must exist in the cluster before deployment** — Swarm
refuses to deploy a stack referencing a missing external config.
Configs are immutable, so rotation means creating a new object with the
next version suffix and bumping the corresponding `*_ENV_VERSION` var.

| Variable                | Required | Default | Description                                                                                                                                                              |
|-------------------------|:--------:|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `BACKEND_ENV_VERSION`   | no       | `v0`    | Version suffix of the backend Swarm config. The compose references `${STACK_PREFIX}_backend_env_${BACKEND_ENV_VERSION}`, mounted at `/run/configs/backend.env`.          |
| `FRONTEND_ENV_VERSION`  | no       | `v0`    | Version suffix of the frontend Swarm config. The compose references `${STACK_PREFIX}_frontend_env_${FRONTEND_ENV_VERSION}`, mounted at `/run/configs/frontend.env`.      |

Create the configs in Portainer (**Configs → Add config**) or via CLI:

```bash
docker config create acme-prod_backend_env_v0 ./backend.env
docker config create acme-prod_frontend_env_v0 ./frontend.env
```

Where each file is plain `KEY=value` lines (shell-sourceable), e.g.:

```bash
# backend.env
ZODB_CACHE_SIZE=50000
PLONE_CONCURRENCY=4
```

If a mounted file ends up empty, the wrapper silently no-ops and the
service starts normally — useful for deploying with a placeholder
`v0` config you fill in later.

## Webhook plan

Same pattern as the other Plone templates: after the stack is deployed,
enable a Portainer service webhook on `backend` and `frontend` and call
them from CI when a new image is built. The webhook reuses the current
image reference, so update `IMAGE_*_TAG` first if you need a different
tag.

Webhook URLs are sensitive — store them in CI secrets, not in this repo.

## Known limitations

- **External Postgres and bucket required.** This template starts
  neither. Provision them, with their credentials and network
  reachability, before deploying.
- **No backups bundled.** Back up both the database (objects and small
  blobs) and the bucket (large blobs). A database dump alone does not
  restore a site whose blobs are in the bucket.
- **First-boot schema creation.** zodb-pgjsonb creates its tables on
  first connect, so the role needs DDL rights on its database.
- **Catalog.** With plone.pgcatalog, a content import through
  plone.exportimport cannot run on a site whose catalog is already
  plone.pgcatalog (it calls `getAllBrains`, which plone.pgcatalog
  refuses): create and import the site on ZCatalog, then switch.
