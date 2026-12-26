The gremion-ui API enforces per-tier in-memory rate limits to cap abuse of
state-changing endpoints and of the command palette's search. The single source of truth is
[`src/lib/server/rate-limit.ts`](https://github.com/Hello-N00del/gremion/blob/main/gremion-ui/src/lib/server/rate-limit.ts) — this
document describes the policy, not the implementation.

Closes gap **G-010** (Wave 3a, task T3.1).

## Policy

| Tier              | Limit | Window | Applies to                                       | Key            | Where enforced                                              |
|-------------------|------:|--------|--------------------------------------------------|----------------|-------------------------------------------------------------|
| Seed              |   5   | 1 hour | `/api/setup/seed` (one budget with the test mail) | Client IP      | Inside the handler, **before** the seed token is compared   |
| Test mail         |   5   | 1 hour | `/api/setup/test-smtp`                            | Client IP, and user id | Inside the handler: per IP **before** its right check, per user after it |
| Public unsubscribe|  10   | 1 hour | `/api/newsletter/unsubscribe`                    | Client IP      | Inside the handler, **before** token lookup                 |
| Newsletter send-now |  3 | 1 hour | `/api/newsletter/[id]/send-now`                  | User id        | Inside the handler, after the role gate                     |
| Palette search    |  60   | 1 minute | `/api/search`, and the search for people to add on a committee page (one shared budget) | Tenant + user id | Inside the handler, after the sign-in and customer checks |
| Invitations       |  60   | 1 hour | `/api/members/invite`, and resend and revoke below it (one shared budget) | Tenant + user id | Inside each handler, after the sign-in check |

> **gremion#22 finding 3:** the Finance-mutation tier (`requireFinanceRateLimit`
> + a `financeRateLimitGuard` hook in `hooks.server.ts`) documented here in an
> earlier revision was carve residue: finance is a leaf microservice, not part
> of this kernel, so there was never an `/api/finance/**` route in
> `gremion-ui/src/routes` for that hook to guard, and no such hook exists in
> `hooks.server.ts`. The helper and its tier were removed from `rate-limit.ts`
> rather than left as dead code describing a gate that doesn't run. A finance
> vertical re-attaching that surface should add its own rate limit at the leaf
> (or reintroduce a tier here scoped to the route it actually owns).

All tiers respond with `429 Too Many Requests`, a JSON envelope
(`{ success: false, error: ... }`), and a fixed `Retry-After: 60` header when
exhausted. The error text is `'Rate limit exceeded'` for `/api/setup/seed` and the
public unsubscribe. Where a page shows the text to a person (the test mail,
newsletter send-now, the palette search and invitations), it follows the person's
language.

## Why these limits

- **Seed and test mail (5/hour):** the seed is guarded by a static token, and
  the cap blunts guessing it. The test mail is guarded by the sign-in: a signed-in
  person with the IT-admin right. It opens an outbound connection to a server
  named in the request, so its per-IP cap runs before the right check, so
  attempts of signed-in people without the right count too. A request without a
  sign-in is refused earlier and is not counted. A second cap of the same size
  counts per person.
- **Unsubscribe (10/hour, IP):** the endpoint is unauthenticated by design
  (one-click email links). IP is the only stable identity available; the
  ceiling is high enough that an entire office sharing an egress IP can
  still unsubscribe in a normal session.
- **Newsletter send-now (3/hour, user):** even with admin role, runaway
  send-now triggers can flood subscribers. The 3/hour cap forces a
  deliberate sending rhythm.

## Enforcement points

Every current tier uses the same pattern: a **per-handler
`require*RateLimit(key)` call** — setup, unsubscribe, newsletter
send-now, palette search and invitations. Each helper returns either a 429 `Response` (to short-circuit) or
`null`. The handler keeps full control over where the check sits relative to
other validation. The test mail's per-person cap is counted in its handler.

(A hook-level guard variant — pattern-matching a route prefix + HTTP method
in `hooks.server.ts` before the handler runs, to avoid replicating the same
check across many route files — was used for finance mutations before that
surface was carved out into its own leaf service. See the finding-3 note
above.)

- **Palette search (60/minute, user):** every search reads the minutes of the
  customer as text and asks the directory for pages of people, so it costs
  more than a plain read. The palette sends one request after each short pause in
  typing and cancels the one before, so steady searching spends the budget
  faster than reading alone; the number and the palette's pause are tuned
  together. The bucket is keyed by
  customer and user id and counted after the sign-in check, so a refused
  sign-in spends nothing. The window is fixed (see the operational notes), and
  the palette tells the person to wait a moment.

## Operational notes

- **In-memory only.** Buckets are stored in a process-local `Map` (see
  `rate-limit.ts`). A horizontally scaled deployment will undercount
  cross-instance — for gremion-ui's single-instance Node deployment this is
  intentional. If we ever scale out, the limiter must move behind Redis.
- **Fixed-window, not rolling.** Each key gets a single bucket whose
  `resetAt` ticks `windowMs` into the future on the first request after
  expiry. This is fine for the current tiers; a burst at the window
  boundary can issue `2*limit` in a short interval, which is well within
  what these limits are designed to cap.
- **`__resetRateLimits()`** in `rate-limit.ts` is a test-only escape
  hatch; production code must not import it.

## Tests

- Route integration:
  [`src/lib/server/rate-limit-routes.integration.test.ts`](https://github.com/Hello-N00del/gremion/blob/main/gremion-ui/src/lib/server/rate-limit-routes.integration.test.ts)
  — one positive + one 429 case per tier.
- Palette search through the real endpoint:
  [`src/routes/api/search/search.test.ts`](https://github.com/Hello-N00del/gremion/blob/main/gremion-ui/src/routes/api/search/search.test.ts)
  (`request budget per person`).
