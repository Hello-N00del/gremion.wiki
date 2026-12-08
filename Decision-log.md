Architecture decisions, with their date. A later change gets a new row; existing rows are not edited or deleted.

The first six rows were shortened when this log moved to the wiki on 2026-12-08. Their original wording is in the repository's history, in `docs/architecture/decision-log.md`.

| ID | Decided | Decision |
|---|---|---|
| DL-001 | 2026-09-24 | There is one migration runner, in the tenant-store package, for every customer database. It takes the database lock before it reads which migrations have run. |
| DL-002 | 2026-09-24 | The kernel API takes over each customer's existing kernel database step by step: add the new structure first, remove the old one later, with a dump before each migration. There is no second identity database and no copying between databases. |
| DL-003 | 2026-09-22 | Valkey replaces Redis for the application cache. |
| DL-004 | 2026-09-24 | Requests carry a W3C trace ID across HTTP and NATS. Trace IDs appear in the logs, and traces are stored in Tempo through Alloy. |
| DL-005 | 2026-09-23 | Each customer gets its own sending account on the platform mail server instead of sharing one. |
| DL-006 | 2026-09-24 | The member import starts as a command-line tool and later moves behind the control panel. |

A row records what was decided, not whether it is built.

Older: [User management, 2026-03-27](https://github.com/Hello-N00del/gremion/blob/main/docs/adr/2026-03-27-user-management.md), from before this log.
