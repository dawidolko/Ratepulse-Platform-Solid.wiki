# Getting Started

## Prerequisites

- Node.js 24 or newer (`.nvmrc` is `24`, `engines.node` is `>=24.0.0`); the fetch and prerender scripts are `.ts` files run directly by Node
- npm
- For browser tests: Chromium for Playwright, once: `npx playwright install chromium`

No API key is required.

## Clone and install

```bash
git clone https://github.com/dawidolko/Ratepulse-Platform-Solid.git
cd Ratepulse-Platform-Solid
npm ci
```

## Run and build

```bash
npm run dev     # vite dev server; a dev middleware serves data/ at /data/
npm run build   # vite build + scripts/build/prerender.ts, output in dist/
npm run serve   # serves dist/ on http://localhost:4173 (behaves like GitHub Pages)
```

## Refresh data

```bash
npm run fetch:nbp   # NBP tables A, B, C and gold
npm run fetch:ecb   # ECB reference rates via Frankfurter
npm run fetch       # both
```

## Checks and tests

```bash
npm run check:secrets
npm run typecheck        # tsc --noEmit
npm run lint             # or lint:fix
npm run format           # or format:check
npm run test:unit        # vitest run
npm run test:seo         # checks on the built pages
npm run test:browser     # theme, interaction, layout and axe suites
npm test                 # test:unit + test:browser
npm run verify           # secrets, typecheck, lint, format, build, SEO
npm run check            # verify + unit tests + browser tests
```

`test:browser` (`tests/run-browser.mjs`) starts the local static server on `dist/` at port 4173 itself unless `TEST_BASE_URL` is set, so run `npm run build` first. The individual suites are also available as `test:theme`, `test:interaction` and `test:a11y`.

## Other scripts

```bash
npm run screenshots    # retakes README screenshots from a running npm run serve
npm run brand:assets   # redraws icons, sharing image and banner
```
