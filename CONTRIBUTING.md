# Contributing

Thanks for looking at Docket. The app is a single-owner job tracker and outreach desk maintained by [Humza Butt](https://github.com/Hum2a). Pull requests are welcome, especially small fixes, docs, and tests.

Please read the [Code of Conduct](CODE_OF_CONDUCT.md) first.

## Before you start

- Open an issue for anything that changes send behaviour, auth, or the database schema. Those paths are easy to get subtly wrong.
- Do not commit `.dev.vars`, Wrangler state, or real secret values. `.dev.vars.example` lists names only.
- Match the UI that is already there. Tokens and layout rules are in [docs/ui.md](docs/ui.md).

## Setup

```bash
npm install
cp .dev.vars.example .dev.vars
npm run db:migrate
npm run dev
```

Full environment notes: [docs/SETUP.md](docs/SETUP.md). Day-to-day commands: [docs/development.md](docs/development.md).

## Making a change

1. Branch from `master`.
2. Keep the diff focused. A send-gate fix and a visual refresh belong in different pull requests.
3. Add or update a Vitest test when you change a gate, a parser, or an API rule. Tests live next to the code (`src/outreach/*.test.ts`, `cli/lib/*.test.ts`, `shared/*.test.ts`).
4. If you add a migration, use the next number in `migrations/` and mention it in the pull request. Do not edit a migration that has already been applied.
5. Update the doc that owns the behaviour (`docs/API.md`, `docs/OUTREACH.md`, `docs/CLI.md`, or `docs/SETUP.md`).

## Before you open the pull request

```bash
npm run typecheck
npm test
```

The pull request template asks which area you touched. Fill it in. If the change needs a production migrate or a new secret name, say so in the notes. Do not run `npm run deploy` or `npm run secrets:sync` against the live Worker as part of a contribution.

## Review

[@Hum2a](https://github.com/Hum2a) reviews changes (see `.github/CODEOWNERS`). Expect questions on anything that can send email, weaken `X-Api-Key`, or rewrite lead history. Bulk upsert must keep ignoring send, reply, and closed-status fields.
