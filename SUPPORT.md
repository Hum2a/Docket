# Support

Docket is maintained by [Humza Butt](https://github.com/Hum2a). It is a personal job-search and outreach desk, published so the repository is complete. It is not a hosted product with a support desk.

## Get going

1. Read [docs/SETUP.md](docs/SETUP.md) for prerequisites, `.dev.vars`, migrations, and deploy.
2. Use [docs/CLI.md](docs/CLI.md) for `npm run lead` and `npm run settings`.
3. Use [docs/API.md](docs/API.md) when you are calling the Worker directly.
4. Outreach send rules live in [docs/OUTREACH.md](docs/OUTREACH.md) and [docs/sending-setup.md](docs/sending-setup.md).

Local app: `npm run dev` → SPA at <http://localhost:5173>, Worker at <http://localhost:8787>.

The deployed app is <https://docket.humza-butt.space>.

## Questions

Open a [feature request](https://github.com/Hum2a/Docket/issues/new?template=feature.yml) for a product idea, or a [bug report](https://github.com/Hum2a/Docket/issues/new?template=bug.yml) if something is broken. Please do not paste secrets.

Security issues go through [SECURITY.md](SECURITY.md), not a public issue.

## What you need locally

| You need | Why |
| --- | --- |
| Node.js 20+ | Vite, Wrangler, the CLIs |
| A Neon Postgres URL | Applications and leads |
| An `API_KEY` | Writes, and outreach reads |
| A Cloudflare account | Deploy, R2 documents |
| A Resend account | Digests and outreach (optional until you send mail) |

Copy `.dev.vars.example` to `.dev.vars` and fill it in. That file is gitignored.
