Gremion ships third-party systems it did not write. When one of them gets a security patch, every council that runs Gremion is told three things: which system is affected, what the risk is without the patch, and when the patch was or will be applied. This applies to hosted and self-hosted councils alike.

This is a procedure for the platform operator. Nothing sends notices automatically.

## Systems covered

| System | Role | Where the version is set |
|---|---|---|
| Keycloak | sign-in | [docker-compose.yml](https://github.com/Hello-N00del/gremion/blob/main/docker-compose.yml): `26.6.1` |
| Synapse | chat | [modules/messaging/synapse/Dockerfile](https://github.com/Hello-N00del/gremion/blob/main/modules/messaging/synapse/Dockerfile): `v1.166.0` |
| LiveKit | audio and video calls | [docker-compose.yml](https://github.com/Hello-N00del/gremion/blob/main/docker-compose.yml): `v1.7.2` |
| Element Call | call screen | [docker/element-call/Dockerfile](https://github.com/Hello-N00del/gremion/blob/main/docker/element-call/Dockerfile): pinned by digest |
| Helios | elections | not in this repository; the elections module is held off |

Versions were read on 2026-12-08. A notice names the version in the release being shipped, so take it from that release's pins files and not from this table.

PostgreSQL, Traefik, Nextcloud, Collabora, PgBouncer, NATS and Redis are not on the required list. Following the same steps for them is recommended.

## 1. Watch

| System | Main source | Also watch |
|---|---|---|
| Keycloak | security advisories of `keycloak/keycloak` | release notes |
| Synapse | security advisories of `element-hq/synapse` | release notes, Matrix security announcements |
| LiveKit | security advisories of `livekit/livekit` | release notes |
| Element Call | security advisories of `element-hq/element-call` | release notes |
| Helios | the `helios-server` repository; it has no advisory feed, so read its releases by hand | |

Cross-check with the GitHub Advisory Database, the CVE record and the BSI warning service (WID). A fix that arrives another way counts too, for example a release note that only says "security" or a report sent through the [security policy](https://github.com/Hello-N00del/gremion/blob/main/SECURITY.md).

## 2. Assess on the same day

Record for each patch:

1. **System and reference:** advisory or CVE number, fixed version, date published.
2. **Exposure:** which Gremion releases and which running instances are in the affected range.
3. **Risk without the patch, in plain words:** the upstream severity, and whether the affected feature can be reached in Gremion. If Gremion is not affected, say so and why. A notice is still published.
4. **Plan:** the release that carries the fix, with the date it was applied or a specific planned date.
5. **Owner:** who prepares the fix.

Security fixes ship at any time. They do not wait for a semester break, and a council that has postponed a feature release still gets them.

## 3. Publish the notice

One notice per advisory, in German and English, with:

- date of publication and of every update
- system, affected versions and fixed version
- link to the upstream advisory
- risk without the patch
- date applied or planned
- what a self-hosted council has to do
- status: `planned` or `applied`

Use only what is already public upstream, and add no detail on how to exploit it. Update a notice in place and never delete it.

Notices appear on the Gremion website, in the same place as the change lists. Hosted and self-hosted councils read the same page.

| Situation | When to publish |
|---|---|
| Fix is ready | no later than the switch to the fixed release |
| Fix is not ready | as soon as there is a planned date; update before that date passes if it slips |
| Not affected | when the assessment is done |

The next feature release's change list links every notice published since the last one.

## 4. Keep a record

Keep one row per patch in the deployment's private records, not in the public repository: reference, system, dates published and seen, outcome with reason, risk statement, release with the fix, planned and applied dates, and a link to the notice.

To check the procedure, pick any row. Its notice must be public, name the system, risk and date, and be no newer than the date the fix was applied.

## At every major release

Proposed, not yet confirmed: review the list of OWASP ASVS Level 2 requirements that Gremion does not meet. If a bundled system, service or module was added, removed or moved to a new major version, reassess the exceptions it touches. Publish the dated list with the change list even if nothing changed.

## Still open

- the longest allowed time between an upstream advisory and the notice
- the address of the notices page
- whether the other third-party systems join the required list
- what counts as a major release while Gremion is below 1.0
