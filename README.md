# Roozbani Daily Manager

The app combines a daily task dashboard with a separate PhD planning page. It runs locally with Vite and uses Drizzle migrations for Cloudflare D1.

| Feature | Interface | Server |
| --- | --- | --- |
| Daily tasks | [Dashboard](app/page.tsx) | [Dashboard data](app/api/dashboard/route.ts) · [Tasks](app/api/tasks/route.ts) |
| Research planning | [PhD page](app/phd/page.tsx) | [Planning actions](app/api/phd/actions/route.ts) |
| Service status | [Worker configuration](wrangler.jsonc) | [Health check](app/api/health/route.ts) |

## Local setup

```bash
npm ci
cp .dev.vars.example .dev.vars
```

Set development values in `.dev.vars`, then initialise the local database.

```bash
npm run db:migrate:local
npm run dev
```

## Verification

Run `npm run typecheck` and `npm run lint` for static checks. `npm test` builds the app and runs the [rendered HTML tests](tests/rendered-html.test.mjs). The [package scripts](package.json) distinguish local migrations from remote ones. Check the target Cloudflare account and database before running a remote migration or deploy.
