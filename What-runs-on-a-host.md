One Gremion host runs one shared stack for all its customers. A new customer adds data, not containers: databases, a Keycloak realm, a broker account and the first user accounts.

The compose files are the source of truth for versions. This page was checked against them on 2026-12-08.

## Compose projects

| Project | What it holds | Defined in |
|---|---|---|
| `<stack>-state` | every database and volume, Keycloak, NATS, the edge, and the third-party systems | [docker-compose.yml](https://github.com/Hello-N00del/gremion/blob/main/docker-compose.yml), [docker-compose.prod.yml](https://github.com/Hello-N00del/gremion/blob/main/docker-compose.prod.yml) |
| `<stack>-app-blue`, `<stack>-app-green` | the Gremion apps and services, once per colour; a release switches from one colour to the other | [docker-compose.app.yml](https://github.com/Hello-N00del/gremion/blob/main/docker-compose.app.yml) |
| `<stack>-ops` | monitoring; no route to council data | [compose/observability](https://github.com/Hello-N00del/gremion/tree/main/compose/observability) |
| `<stack>-mail` | the platform mail server (Stalwart) | [infra/host/mail](https://github.com/Hello-N00del/gremion/tree/main/infra/host/mail) |

A colour owns no data, so switching back does not move any. Limits and cost per service are in [The pooled stack](https://github.com/Hello-N00del/gremion/blob/main/docs/ops/pooled-stack-layout.md).

## State project

| Component | Version | Runs |
|---|---|---|
| PostgreSQL | `postgres:18-alpine` | always: the kernel server and the governance server; one more server per module that has its own database |
| PgBouncer | `v1.25.2-p0` | in production |
| Keycloak | `26.6.1` | always |
| NATS | `2.12.15-alpine` | always |
| Traefik | `v3.7.17` | in production, with a Docker socket proxy in front of the Docker API |
| Synapse (Matrix) | `v1.166.0` | with the `messaging` profile |
| Nextcloud | `33-apache`, with its own Redis 7 | with the `nextcloud` profile |
| Nextcloud background jobs (`nextcloud-cron`) | the same image as Nextcloud | with the `nextcloud` profile |
| Collabora | `26.04.6.2.1` | with the `collabora` profile |
| LiveKit | `v1.7.2` | with the `video` profile |
| Element Call | pinned by digest | with the `video` profile |
| Legal pages, log shipper (Vector) | built from this repository | always |
| Fallback page | built from this repository | in production |
| Mailpit | `v1.30.1` | development only |

Third-party images are pinned by digest. Gremion's own images are released by digest too, see [Deployment](https://github.com/Hello-N00del/gremion/wiki/Deployment).

### Nextcloud apps and the app store

Nextcloud runs four apps that Gremion needs: `groupfolders`, `polls`, `richdocuments` and `user_oidc`. Each is pinned by version and checksum in [docker/nextcloud/apps.lock](https://github.com/Hello-N00del/gremion/blob/main/docker/nextcloud/apps.lock) and baked into the image. The Nextcloud app store is switched off (`appstoreenabled` is the boolean `false`): `config/custom.config.php` sets it for a fresh install and the before-starting hook [disable-appstore.sh](https://github.com/Hello-N00del/gremion/blob/main/docker/nextcloud/hooks/before-starting/disable-appstore.sh) sets it again on every container start. No update from the Nextcloud admin page can move a pinned app, and an app is only ever enabled from the copy on disk (`gremion-enable-app`), never downloaded.

A data volume keeps the apps it already has, so an image bump does not reach an existing volume by itself. `gremion-services wire` refuses an app that is not enabled at its pin and changes nothing; `gremion-services align-apps` puts it back, see [Deployment](https://github.com/Hello-N00del/gremion/wiki/Deployment#nextcloud-apps-that-drifted-from-their-pins) and [pilot-services.md](https://github.com/Hello-N00del/gremion/blob/main/docs/ops/pilot-services.md).

### Nextcloud background jobs

`nextcloud-cron` runs Nextcloud's background jobs every 5 minutes. They clear away the parts of unfinished uploads, thin out old file versions and remove deleted calendar entries for good after Nextcloud's default times; this repository sets none of its own. The service is unhealthy when the last completed run is more than 2 hours old, and `gremion-cd` refuses a release while a state service is unhealthy. What is kept for how long is in [compliance.md](https://github.com/Hello-N00del/gremion/blob/main/docs/compliance.md), section 2.3.

The nightly backup stops this service while it archives the volume with Nextcloud's files, and starts it again afterwards, also when the run fails. An installed host gets this with its host programs. See the [backup runbook](https://github.com/Hello-N00del/gremion/blob/main/docs/ops/runbook/backup.md).

### Importing many or large files

The Files page takes whole folders. A file above 10 MiB goes up in parts, so there is no size limit per file; the storage limit of the customer still applies. Starting the same import again skips what is there already with the same name and size. An uploaded or imported file keeps the modification date it had on the device; a file that replaces another one is dated by the day it is replaced. What to watch on the host meanwhile is in [pilot-services.md](https://github.com/Hello-N00del/gremion/blob/main/docs/ops/pilot-services.md).

### Files in the chat

A chat message holds up to 20 photos and videos or one other file, 20 MB per file. The chat server stores them on its own volume. Deleting a message removes its files, and a file nobody opened for 365 days is removed while its message stays. No daily amount per person is set, and files are not scanned for viruses. Types, limits and how to set a daily amount: [messaging module](https://github.com/Hello-N00del/gremion/blob/main/modules/messaging/README.md).

### Collabora server warnings

The compose file starts Collabora with `--o:logging.disable_server_audit=true`. That switches off only the "check your server warnings" bar and dialog that the editor shows to an administrator; the same findings stay in the container log. Re-check the key against the pinned image's own `coolwsd.xml` on every Collabora bump, because a key the image does not know is ignored silently ([docker/collabora/Dockerfile](https://github.com/Hello-N00del/gremion/blob/main/docker/collabora/Dockerfile)).

## App project

Each colour runs the web app (`gremion-ui`), the public portal (`gremion-public`), the control panel and the [kernel API](https://github.com/Hello-N00del/gremion/wiki/Kernel-API-service). The calendar, content, newsletter and board services start with their own profile. Migrations and customer creation run as one-off containers.

## Monitoring project

Grafana 12.4.0, Prometheus v3.1.0, Loki 3.7.0, Tempo 2.10.0, Alloy v1.14.0 and the blackbox exporter v0.26.0. Only the operator can reach it.

Apart from this project, a host with [continuous deployment](https://github.com/Hello-N00del/gremion/blob/main/docs/ops/continuous-deployment.md) mails the operator when its disk fills up. The watchdog reads the filesystem of the installation every ten minutes and mails from 80 percent (`CD_DISK_WARN_PCT`), then once a day while it lasts. It runs on the server it watches, so it does not replace a check from outside. An installed host gets this with its host programs.

## What does not run here

- **Helios**, the election server. The elections module is held off, see [Elections scope](https://github.com/Hello-N00del/gremion/blob/main/docs/compliance/elections-scope.md).
- **Vaultwarden.** The vault module only links to an instance a council runs elsewhere.
- **The vault and finance services.** Both modules are off in the default build, see [Modules](https://github.com/Hello-N00del/gremion/blob/main/docs/modules.md).

## Adding a service during the pilot

No new service is added to a pilot host unless it is one of these:

1. a logged security fix
2. a fix needed to pass an acceptance gate
3. a dated exception that names the requirement it serves
4. part of the monitoring stack
5. a dated, additive step towards the planned architecture

The first two may only repair what exists. The other three may add something new.
