# UI

The boards at `/` and `/outreach` are the reference. Tokens live in `web/src/styles.css` under `:root`. The same notes are applied by the editor rules in `.cursor/rules/` when you edit `web/`; this page is the copy for people reading the repo.

## Tokens

- Colours: `--ink`, `--muted`, `--surface`, `--panel`, `--line`, `--accent` (`#0f6e56`), `--accent-soft`, `--warn*`, `--danger*`
- Type: Fraunces (`--font-display`) for titles and the wordmark; DM Sans (`--font-ui`) for body and controls
- Radius: `--radius` (12px). Buttons and inputs are often 10px. Pills use `999px`.

## Vocabulary

Reuse these classes. Do not invent a parallel set.

- Layout: `.app-shell`, `.page-head`, `.panel`, `.detail-grid`
- Actions: `.btn`, `.btn-primary`, `.btn-ghost`, `.btn-danger`
- Forms: `.field`, `.form-grid`, `.section`, `.checkbox-row`
- Chips: `ContactRouteChip`, `DemoChip`, `.badge`

Prefer classes over inline styles. One primary action per view (`.btn-primary`); everything else is a ghost button. Stay on cool gray and teal.

Do not add Tailwind or a second component library unless someone asks for it. Do not introduce another font stack or another accent colour.

## Outreach lead detail

`/outreach/leads/:id` should be readable in one glance. The editor rule in `.cursor/rules/outreach-detail-ux.mdc` checks this while you edit outreach pages.

### First viewport

1. **Summary strip** — business name in Fraunces, contact-route and demo chips, email, priority, industry and location, sent and reply state, send-readiness.
2. **Action bar** — one primary send button. Approve, Send, and Delete are ghosts. The status select sits nearby.
3. **Review reasons** — only when there are some.

### Below the fold

- Draft, then a preview of the message as it will be sent.
- The edit form (`.field` / `.section`) and a side column for the thread, notes, and reminders.
- Audit JSON inside a `<details>` toggle. Do not dump raw JSON into the first screen.

Reuse `DemoChip`, `ContactRouteChip`, `LeadStatusSelect`, and `SendEmailButton`. Scores use `.score-pills`.

Avoid a row of only ghost buttons, a draft panel above the identity, and a second `DemoChip` that does not add information.
