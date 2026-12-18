# portainer-stacks

[Portainer App Templates](https://docs.portainer.io/admin/templates/build) for
the Simples Consultoria / Tangrama Swarm cluster.

Each template is a Swarm-mode `docker-compose.yml` plus metadata that lets a
non-DevOps user spin up a new stack from the Portainer UI by filling in a
form.

This repository is **content only** — nothing here runs on its own. Portainer
fetches `templates.json` and the per-template compose files at deploy time.

## How Portainer consumes this repo

1. Portainer (Settings → App Templates) is configured with the raw URL of
   `templates.json` from this repo:

   ```
   https://raw.githubusercontent.com/simplesconsultoria/portainer-stacks/main/templates.json
   ```

2. Portainer reads `templates.json` and lists each entry under **App Templates**.
3. The user picks a template, fills in env vars in the form, and clicks **Deploy**.
4. Portainer fetches the referenced compose file, substitutes the env vars,
   and creates a Swarm stack.

## Layout

```
Makefile             Validation entrypoints: make all (lint + check-env + validate)
templates.json       Portainer App Templates v3 index, served raw to Portainer

<template-id>/
├── docker-compose.yml   Swarm-mode compose, ${VAR} placeholders
├── logo.png             Icon shown in Portainer (≤ 64×64 PNG)
├── .env.sample          Placeholder env values for `make validate`
└── README.md            Template doc: what it is, env vars, storage layout, webhooks
```

## Available templates

| ID                 | Description                                                                |
|--------------------|----------------------------------------------------------------------------|
| `plone-zeo-nfs`    | Plone 6 (ZEO storage, backend, Volto) — persistent, NFS-backed             |
| `plone-zeo-nfs-varnish` | `plone-zeo-nfs` behind a Varnish cache, with a purger that reaches every Varnish replica |
| `plone-demo`       | Plone 6 (backend + Volto) — stateless sandbox, data lost on restart        |
| `plone-relstorage` | Plone 6 (backend + Volto) — RelStorage against an externally-managed Postgres |
| `plone-pgjsonb`    | Plone 6 (backend + Volto) — zodb-pgjsonb against an externally-managed Postgres, large blobs in an S3 bucket (R2) |
| `classic-zeo-nfs`  | Plone Classic 3.1 – 4.3 (legacy ZEO server + backend, no frontend) — persistent, NFS-backed |
| `classic-demo`     | Plone Classic 1.0 – 4.2 (backend only, no frontend) — stateless; fits archive images that ship their database |
| `swarm-cronjob`    | `crazymax/swarm-cronjob` — schedule cron jobs on Swarm services via labels |

## Companion: `cluster_playbook`

Templates that need persistent storage (e.g. `plone-zeo-nfs`) rely on the
`cluster_playbook` Ansible repo to pre-create per-instance NFS directories
**before** a stack is deployed. Each NFS-backed template here needs a
matching `playbooks/<id>-site.yml` over there (the one for
`classic-zeo-nfs` is not written yet). Stateless templates
(e.g. `plone-demo`, `classic-demo`) need no companion playbook. See `.claude/CLAUDE.local.md`
for the full split of responsibilities.

## Adding a new template

See `.claude/CLAUDE.local.md` for the full checklist. Short version: pick
an `<id>`, create the directory with the four files above, append an entry
to `templates.json`, write the matching folder-prep playbook in
`cluster_playbook` if the template needs NFS, run `make all` locally, and
test on staging before merging.
