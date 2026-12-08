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
| Collabora | `26.04.6.2.1` | with the `collabora` profile |
| LiveKit | `v1.7.2` | with the `video` profile |
| Element Call | pinned by digest | with the `video` profile |
| Legal pages, log shipper (Vector) | built from this repository | always |
| Fallback page | built from this repository | in production |
| Mailpit | `v1.30.1` | development only |

Third-party images are pinned by digest. Gremion's own images are released by digest too, see [Deployment](https://github.com/Hello-N00del/gremion/wiki/Deployment).

## App project

Each colour runs the web app (`gremion-ui`), the public portal (`gremion-public`), the control panel and the [kernel API](https://github.com/Hello-N00del/gremion/wiki/Kernel-API-service). The calendar, content, newsletter and board services start with their own profile. Migrations and customer creation run as one-off containers.

## Monitoring project

Grafana 12.4.0, Prometheus v3.1.0, Loki 3.7.0, Tempo 2.10.0, Alloy v1.14.0 and the blackbox exporter v0.26.0. Only the operator can reach it.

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
