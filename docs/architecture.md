# Architecture

Docket is one Cloudflare Worker that serves a React SPA and a Hono API. A second, smaller Worker (`mail-router/`) only forwards inbound mail. There is no separate backend process and no login service.

```text
browser ──► docket Worker (Hono + assets)
              ├── Neon Postgres   applications, leads, settings
              ├── R2 (DOCS)       CVs and other documents
              └── Resend          digests and outreach

inbound mail ──► docket-mail-router ──► personal inbox
                      └── best-effort POST to Docket's inbound webhook
```

## Runtime

| Piece | Where | Role |
| --- | --- | --- |
| SPA | `web/` | React 19, React Router 7, Vite. Built to `dist/`. |
| API | `src/index.ts` | Job-search routes, health, document downloads. |
| Outreach API | `src/outreach-routes.ts` | Leads, settings, analytics, webhooks. Mounted on the same Hono app. |
| Send path | `src/outreach-send.ts`, `src/outreach/` | Gates, copy, warm queue, preflight. |
| Shared types | `shared/` | Zod schemas and gates imported by the Worker and the SPA (`@shared`). |
| CLI | `cli/` | Thin HTTP clients. They call the deployed or local API; they do not open Postgres. |
| Migrations | `migrations/001`–`009` | Applied in filename order by `scripts/db.mjs`. |
| Mail router | `mail-router/` | Its own Wrangler config and its own secrets. |

`wrangler.toml` binds the built SPA as `ASSETS` with single-page-application fallback, and binds the bucket `docket-documents` as `DOCS`. The custom domain is `docket.humza-butt.space`.

## Two modes, one shell

The header switches **Job Search** and **Outreach**. The choice is stored in the browser and is not an account. Routes:

| Mode | Routes |
| --- | --- |
| Job search | `/`, `/list`, `/apps/:id`, `/stats`, `/settings` |
| Outreach | `/outreach`, `/outreach/list`, `/outreach/queue`, `/outreach/sent`, `/outreach/leads/:id`, `/outreach/stats`, `/outreach/settings` |

Job statuses are `wishlist`, `applied`, `interview`, `offer`, `rejected`. Lead statuses run from `sourced` through `won` / `lost` (see `LEAD_STATUSES` in `shared/outreach.ts`).

## Auth

There are no users.

- Job-search `GET`s are public, including the board data.
- Mutations, document signing, digest, and test email require `X-Api-Key`.
- Outreach routes that return lead data require the same key. `GET /api/outreach/preflight` is public so the header chip can render.
- Unsubscribe links are signed. The Resend inbound webhook checks `RESEND_INBOUND_SECRET`.

The SPA stores the key in the browser so the owner can use the UI. Treat a leaked key as full access to writes and to the lead book.

## Data

Postgres holds applications, notes, reminders, document metadata, app settings, leads, lead messages, suppressions, and outreach settings. File bytes live in R2; the database stores the key and a signed download URL is minted on demand.

Outreach copy is plain text. The Worker appends the postal address and the unsubscribe link. Observation lines come from audit fields on the lead, not from an LLM. Demos are hosted by a sibling project at `https://demo.humza-butt.space/{slug}/`, not by this Worker.

## What does not run on a timer

`wrangler.toml` has no cron triggers. These run only when something calls them:

- `POST /api/outreach/autosend`
- `POST /api/outreach/sequence`
- `POST /api/digest/run`

Autosend stays off while dry run is on or preflight is red. See [OUTREACH.md](OUTREACH.md).

## Related docs

- [development.md](development.md) — local loop and tests
- [deployment.md](deployment.md) — production Worker, R2, mail router
- [API.md](API.md) — route table
- [ui.md](ui.md) — visual system, including the notes that also live in `.cursor/rules/`
