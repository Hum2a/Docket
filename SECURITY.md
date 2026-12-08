# Security policy

Docket is a single-owner app. There is no user login. Job-search reads are open on purpose; writes, and every outreach route that can show lead data, require the `X-Api-Key` header.

## Reporting a vulnerability

Please report vulnerabilities privately. Do not open a public GitHub issue, and do not include live secrets in the report.

Use [GitHub private vulnerability reporting](https://github.com/Hum2a/Docket/security/advisories/new), or contact [Humza Butt](https://github.com/Hum2a) directly.

Include what you tried, the affected route or file, and the impact you can demonstrate. A fix will be acknowledged on that same thread. There is no bug-bounty programme.

## What to include

A useful report names the endpoint or file, the conditions required (local Worker, production, a missing header), and why the behaviour is worse than the documented auth model in [docs/API.md](docs/API.md).

Do not send:

- `DATABASE_URL`, `API_KEY`, `RESEND_API_KEY`
- `RESEND_INBOUND_SECRET`, `UNSUBSCRIBE_SIGNING_KEY`
- contents of `.dev.vars` or Cloudflare secret values
- real lead exports, inboxes, or postal addresses

## In scope

- Authentication and authorisation on `/api/*` (including outreach reads)
- Signed document download tokens and unsubscribe tokens
- The Resend inbound webhook and `mail-router/` forwarding path
- Secret handling in `scripts/secrets.mjs` and deploy scripts
- Injection, XSS, or open redirects in the SPA or email templates

## Out of scope

- The lack of multi-user accounts. That is the product.
- Unauthenticated `GET`s on job-search routes (`/api/applications`, `/api/stats`, and similar). Those are documented as public.
- `GET /api/outreach/preflight`, which is public so the header can show readiness.
- Social-engineering the owner, or issues that require a stolen `API_KEY`.
- Third-party services (Neon, Cloudflare, Resend) except where Docket misuses them.

## Supported versions

| Version | Supported |
| --- | --- |
| `master` (the deployed Worker `docket`) | Yes |
| Older history under the `jobtracker` Worker name | No |

Secrets belong in Wrangler (`wrangler secret put`) or a gitignored `.dev.vars`. Never commit them.
