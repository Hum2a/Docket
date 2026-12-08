# Development

Local Docket is two processes: Vite for the SPA and Wrangler for the Worker. `npm run dev` starts both.

## Prerequisites

- Node.js 20 or newer
- A Neon connection string and an `API_KEY` in `.dev.vars` (see [SETUP.md](SETUP.md))
- Wrangler logged in only when you touch Cloudflare (R2, secrets, deploy)

## Everyday commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Vite on port 5173 and Wrangler on port 8787. Vite proxies `/api` to the Worker. |
| `npm run dev:web` / `dev:api` | Either process on its own. |
| `npm run build` / `build:web` | Production SPA into `dist/`. |
| `npm run typecheck` | `tsc` for the Worker, `web/`, and `cli/`. |
| `npm test` | Vitest once. `npm run test:watch` to keep it running. |
| `npm run db:ping` | Check `DATABASE_URL`. |
| `npm run db:status` | Applied migrations versus files on disk. |
| `npm run db:migrate` | Apply pending `migrations/*.sql` in order. |
| `npm run lead -- …` | Outreach lead CLI. See [CLI.md](CLI.md). |
| `npm run settings -- …` | Outreach settings CLI. |
| `npm run env:merge` | Add missing keys from `.dev.vars.example`. Never overwrites. |
| `npm run secrets:local` | Generate signing secrets into `.dev.vars` only. |
| `npm run secrets:dry-run` | Print what a sync would push. |
| `npm run recheck-corporate` | Re-evaluate corporate-subscriber flags. |

Serve the built SPA from the Worker the way production does:

```bash
npm run build:web
npx wrangler dev
```

## Layout

```text
cli/            lead and settings CLIs
docs/           this documentation
mail-router/    separate Email Routing Worker
migrations/     SQL, applied in order
scripts/        db, secrets, env merge, deploy
shared/         schemas and gates used by Worker and web
src/            Worker
src/outreach/   send gates, copy, preflight, tests
web/            React SPA
```

## Tests worth knowing

Send behaviour is covered next to the implementation: `src/outreach/canAutoSend.test.ts`, `warmSend.test.ts`, `preflight.test.ts`, `routeAuth.test.ts`, `copy.test.ts`, and `shared/manualGate.test.ts`. If you change a gate, extend the test rather than only trying it in the UI.

The CLIs read `API_KEY` from the environment or `.dev.vars`. Do not add a flag that takes the key on the command line.

## UI

Styles live in `web/src/styles.css`. Reuse the classes and components already on the boards. The short version is in [ui.md](ui.md), which is the same guidance the editor rules in `.cursor/rules/` enforce while you edit `web/`.

## Secrets

`.dev.vars` is gitignored. `.dev.vars.example` is the template. Never put a live database URL, Resend key, or signing key in a commit, a doc, or an issue.
