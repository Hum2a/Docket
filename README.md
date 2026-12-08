# Docket

**The desk for a job search, and the outreach that follows it.**

[![Live](https://img.shields.io/badge/live-docket.humza--butt.space-0f6e56)](https://docket.humza-butt.space)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Docket is a single-owner web app: a kanban for applications, and a B2B lead pipeline that will not send until the demo, the copy, and the sending identity are actually ready. The interface is a React single-page app. A Cloudflare Worker serves that app and the API, with Neon Postgres for data, R2 for documents, and Resend for mail.

**Live:** [docket.humza-butt.space](https://docket.humza-butt.space)

| Mode | What you can do |
| --- | --- |
| **Job Search** | Kanban, application list, notes, reminders, a document store, stats, and digest email |
| **Outreach** | Lead pipeline, demo-gated sends, a warm consent lane, follow-ups, reply ingest, analytics |

There is no login. You hold one `API_KEY`. Job-search reads are open; writes, and outreach reads that show lead data, require the `X-Api-Key` header.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

**Job search**

- Board, list, and detail for applications. Statuses are wishlist, applied, interview, offer, and rejected.
- Notes (create and delete) and reminders (create, complete, delete).
- Document upload to R2, with a signed download link.
- Stats, JSON import, and settings for who receives mail.
- A notification when you add an application or change its status, a manual reminder digest, and a test-email button. Nothing here runs on a cron.

**Outreach**

- Board, list, queue, sent history, lead detail, stats, and settings.
- Plain-text email. The Worker adds the postal address and a signed unsubscribe link. Observation lines come from the lead's audit fields.
- Cold sends and a warm lane (personal From address, recorded consent, optional next-weekday queue).
- Preflight in the header: Live, Dry run, Paused, or Not configured.
- Quality gates. Some failures block a send; others are warnings you have to acknowledge. Suppressions always block.
- Bulk upsert that does not overwrite send, reply, or closed-status history.
- CLIs for leads and settings. The API key stays in the environment.

Demos are published by a sibling Worker at `https://demo.humza-butt.space/{slug}/`, not by this repository. Autosend and manual send both require a ready demo and a URL.

## Tech stack

- **UI** — React 19, Vite, React Router, Recharts, `@dnd-kit`. Fraunces and DM Sans.
- **API** — Cloudflare Worker, [Hono](https://hono.dev), serving the built SPA from an assets binding
- **Database** — Neon Postgres (`migrations/001` through `009`)
- **Files** — R2 bucket `docket-documents` (binding `DOCS`)
- **Email** — Resend, for job digests and outreach
- **Validation** — Zod schemas in `shared/`, used by the Worker and the SPA
- **Tests** — Vitest

## Getting started

### Prerequisites

- Node.js 20+
- A [Neon](https://neon.tech) Postgres database
- A Cloudflare account (deploy and R2). Optional until you deploy.
- A Resend account if you want digests or outreach mail. Optional until then.

### Install

```bash
npm install
cp .dev.vars.example .dev.vars
```

Edit `.dev.vars`. You need `DATABASE_URL` and `API_KEY` to do anything useful. Leave the optional values empty until you send mail. Never commit `.dev.vars`.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | Neon connection string |
| `API_KEY` | Yes | `X-Api-Key` for writes and outreach reads |
| `RESEND_API_KEY` | No | Sending mail |
| `DIGEST_TO`, `DIGEST_FROM` | No | Job reminder digests |
| `OUTREACH_FROM` | No | Cold-lane From header. Must not be the personal domain. |
| `OUTREACH_REPLY_TO` | No | Cold-lane Reply-To |
| `OUTREACH_POSTAL_ADDRESS` | Before real sends | Identity footer |
| `OUTREACH_PERSONAL_FROM` | No | Warm-lane From |
| `OUTREACH_PERSONAL_REPLY_TO` | No | Warm-lane Reply-To |
| `RESEND_INBOUND_SECRET` | No | Inbound webhook auth. `npm run secrets:local` can generate it. |
| `UNSUBSCRIBE_SIGNING_KEY` | No | Signed unsubscribe tokens. Generated the same way. |

```bash
npm run db:migrate
npm run dev
```

- SPA: <http://localhost:5173> (proxies `/api` to the Worker)
- Worker: <http://localhost:8787>

`npx wrangler login` when you are ready to create the R2 bucket or deploy. The longer version, including a migration that was applied by hand, is in [docs/SETUP.md](docs/SETUP.md).

## Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Vite and Wrangler together |
| `npm run build` / `build:web` | Build the SPA into `dist/` |
| `npm run deploy` | Build and `wrangler deploy` |
| `npm run deploy:full` | Merge env keys, sync secrets, migrate, build, deploy |
| `npm run env:merge` | Add missing keys from `.dev.vars.example` |
| `npm run typecheck` | Typecheck the Worker, the SPA, and the CLI |
| `npm test` | Vitest |
| `npm run db:migrate` / `db:status` / `db:ping` | Neon migrations |
| `npm run lead` / `settings` | Outreach CLIs |
| `npm run secrets:sync` / `:local` / `:dry-run` | Generate and sync secrets |
| `npm run r2:create` | Create the `docket-documents` bucket |
| `npm run recheck-corporate` | Re-check corporate-subscriber flags |

## Project structure

```text
cli/            lead and settings CLIs
docs/           setup, API, outreach, architecture
mail-router/    Cloudflare Email Routing Worker
migrations/     SQL migrations (001–009)
scripts/        database, secrets, and deploy helpers
shared/         Zod schemas and send gates
src/            Cloudflare Worker (Hono)
web/            React SPA
wrangler.toml   Worker name, domain, R2 binding
```

How the pieces talk to each other: [docs/architecture.md](docs/architecture.md).

## Deployment

The custom domain is set in `wrangler.toml`. A normal code deploy is `npm run deploy`. When secrets or SQL changed, use `npm run deploy:full`.

The mail router is a second Worker. Deploy it with `mail-router/wrangler.toml`, and read [docs/sending-setup.md](docs/sending-setup.md) before you touch MX records. Details: [docs/deployment.md](docs/deployment.md).

A few product rules that surprise people:

- Notes are create and delete only. Reminders are create, complete, and delete.
- Outreach bulk upsert never overwrites send, reply, or closed-status history.
- Autosend stays off until dry run is disabled and preflight is green.
- There is no multi-user auth and no billing.

## Documentation

| Doc | Contents |
| --- | --- |
| [Setup](docs/SETUP.md) | `.dev.vars`, migrations, R2, secrets |
| [Development](docs/development.md) | Local loop, tests, where code lives |
| [Architecture](docs/architecture.md) | Worker, data, auth, what does not run on a timer |
| [Deployment](docs/deployment.md) | Production Worker and the mail router |
| [Outreach](docs/OUTREACH.md) | Pipeline, send gates, demos, compliance |
| [Sending setup](docs/sending-setup.md) | Warm and cold DNS, replies |
| [API](docs/API.md) | HTTP endpoints and auth |
| [CLI](docs/CLI.md) | `lead` and `settings` |
| [UI](docs/ui.md) | Visual system and the lead-detail layout |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests are welcome; please keep secrets out of them. Behaviour that affects other people in the community is covered by the [Code of Conduct](CODE_OF_CONDUCT.md). Vulnerability reports go through [SECURITY.md](SECURITY.md), not a public issue. Questions about setup: [SUPPORT.md](SUPPORT.md).

## Licence

[MIT](LICENSE). Copyright (c) 2026 Humza Butt.

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a) · [Hum2a/Docket](https://github.com/Hum2a/Docket)
