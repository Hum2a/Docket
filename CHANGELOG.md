# Changelog

Notable changes to Docket, taken from the git history. The package version in `package.json` is `2.0.0`. Dates are the days the work landed on `master`. This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- MIT licence, contributing guide, code of conduct, security policy, support notes, changelog, editor config, code owners, and GitHub issue and pull request templates.
- Architecture, development, deployment, and UI notes under `docs/`.

## [2.0.0] — 2026-09-19

The Cloudflare Worker is `docket`, on `docket.humza-butt.space`. The earlier Worker name `jobtracker` is retired.

### Added

- Warm (personal) sending lane: `OUTREACH_PERSONAL_FROM` and `OUTREACH_PERSONAL_REPLY_TO`, consent recording, and weekday queueing.
- Migrations `008_consent_lane.sql` and `009_send_friction.sql` (observation override, opening hours, acknowledged warnings).
- `npm run deploy:full`: merge missing env keys, sync secrets, migrate, build, deploy.
- Corporate-subscriber checks and a recheck script (`npm run recheck-corporate`).
- `mail-router/` for forwarding mail that arrives on the personal domain, with Docket logging as a best-effort side effect.

### Changed

- Autosend, the follow-up sequence, and the job-reminder digest no longer run on a cron. They run when you call them.
- Outreach docs describe cold and warm gates, including warnings that must be acknowledged before a manual send.

## [2.0.0] — 2026-07-25 to 2026-07-27

### Added

- Outreach pipeline: leads, notes, reminders, messages, suppressions, and outreach settings (migration `003` onward).
- Plain-text cold email with a postal footer and a signed unsubscribe link.
- Preflight checks, demo status, custom drafts, message retries, and keyset pagination on the leads API.
- Vitest coverage for send gates, copy, preflight, and route auth.
- `lead` and `settings` CLIs. The API key is read from the environment, not from argv.
- Analytics, CSV export, and a sent-message browser in the SPA.
- Quality gates for business name, location, freemail, and generic observation lines.
- Secrets helper (`npm run secrets:sync`, `:local`, `:dry-run`) and `.dev.vars.example`.

### Changed

- Outreach reads that expose lead data require `X-Api-Key`. Job-search GETs stay public.
- SPA deep links are served by the Worker asset binding.
- Bulk lead upsert does not overwrite send, reply, or closed-status history.

## [2.0.0] — 2026-07-19 to 2026-07-21

### Added

- Docket 2.0.0: React 19 SPA (Vite), Hono Worker, Neon Postgres, and the R2 bucket `docket-documents`. Renamed from JobTracker.
- Job board, list, detail, stats, and settings. Statuses: wishlist, applied, interview, offer, rejected.
- Notes (create and delete), reminders (create, complete, delete), document upload with signed download URLs, and JSON import.
- Resend notifications on create and status change, a manual reminder digest, and a test-email button.
- Database scripts: `db:migrate`, `db:status`, `db:ping`.
- Favicon, apple touch icon, and theme colour.

[Unreleased]: https://github.com/Hum2a/Docket/compare/master...HEAD
