# Deployment

Production is the Worker named `docket` on the custom domain in `wrangler.toml`:

```text
https://docket.humza-butt.space
```

The SPA is not a separate static host. `npm run build:web` writes `dist/`, and Wrangler uploads that directory as the `ASSETS` binding.

## First-time Cloudflare setup

```bash
npx wrangler login
npm run r2:create
```

`r2:create` makes the bucket `docket-documents` (binding `DOCS`). Create it once.

Secrets are not in `wrangler.toml`. Set them with `wrangler secret put` or with the helper:

```bash
npm run secrets:dry-run
npm run secrets:sync
```

`secrets:sync` reads `.dev.vars`, fills generated values for `RESEND_INBOUND_SECRET` and `UNSUBSCRIBE_SIGNING_KEY` when they are empty, and pushes the known keys. Names and which ones are required are listed in [SETUP.md](SETUP.md). Do not echo those values into logs or docs.

## Release

```bash
npm run deploy
```

builds the SPA and runs `wrangler deploy`.

```bash
npm run deploy:full
```

runs, in order: env merge, secret sync, `db:migrate`, SPA build, `wrangler deploy`. Use it when the database or the secret set changed. Use `deploy` when you only changed code and the schema is already current.

There is no cron on this Worker. After deploy, autosend, follow-ups, and the reminder digest still wait for an explicit call. See [OUTREACH.md](OUTREACH.md).

## Mail router

Replies on the personal domain are a second Worker, configured in `mail-router/wrangler.toml` (`docket-mail-router`). Deploy it on its own:

```bash
npx wrangler deploy --config mail-router/wrangler.toml
```

Its secrets (`FORWARD_TO`, `RESEND_INBOUND_SECRET`) are set from that directory. DNS and the warm/cold split are in [sending-setup.md](sending-setup.md). Check existing MX records before changing them.

## After the rename

The Worker used to be called `jobtracker`. Deploys now target `docket`. If an old Worker is still listed in the Cloudflare dashboard, remove it there so traffic and secrets are not split across two names.

## Check

```bash
npm run typecheck
npm test
npm run lead -- preflight
```

`GET /api/health` should report `db: connected` once `DATABASE_URL` is on the Worker.
