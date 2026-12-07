# Deployment

The site is deployed to GitHub Pages at **https://ratepulse.dawidolko.pl** (root [`CNAME`](https://github.com/dawidolko/Ratepulse-Platform-Solid/blob/main/CNAME) and [`public/CNAME`](https://github.com/dawidolko/Ratepulse-Platform-Solid/blob/main/public/CNAME); the build output must contain `dist/CNAME`).

## Workflows

### `deploy.yml` - Deploy to GitHub Pages

- **Triggers:** push to `main`, `workflow_dispatch` (also started by `update-data.yml`)
- **Node:** from `.nvmrc` (24)
- **Jobs:**
  1. `verify` - `check:secrets`, `typecheck`, `lint`, `format:check`, `test:unit`
  2. `build` - install Chromium (cached), `npm run build`, `test:seo`, `test:browser`, then check that `dist/` contains `index.html`, `en/index.html`, `404.html`, `CNAME`, `.nojekyll`, `sitemap.xml`, `robots.txt`, `llms.txt`, `og-default.png`, `data/meta.json`; upload `dist` as the Pages artifact (hidden files included)
  3. `deploy` - `actions/deploy-pages@v5`

### `update-data.yml` - Update data

- **Triggers:** cron `25 15 * * 1-5` (15:25 UTC, Monday to Friday, after the ECB fixing), `workflow_dispatch`
- **Steps:**
  - `node scripts/fetch/nbp.ts` - NBP Web API (`https://api.nbp.pl/api`): exchange rate tables A, B, C and gold prices (`cenyzlota`)
  - `node scripts/fetch/ecb.ts` - Frankfurter ECB provider (`https://api.frankfurter.dev/v2/providers/ecb/rates`)
  - Commit `data/` only if something other than `data/meta.json` changed, push, then `gh workflow run deploy.yml --ref main`
- **Permissions:** `contents: write`, `actions: write`

## Environment variables

No secrets are needed; `.env.example` holds no variables.

| Name | Purpose |
| --- | --- |
| `SITE_URL` | Site address used by the prerender step and SEO tests (default `https://ratepulse.dawidolko.pl`) |
| `TEST_BASE_URL` | Run the browser suites against another server instead of the local one |
| `GH_TOKEN` | Workflow token used to dispatch the deploy |

`import.meta.env.BASE_URL` (Vite) is used to locate `data/` at runtime.
