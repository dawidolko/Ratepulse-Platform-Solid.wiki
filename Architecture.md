# Architecture

A static multi-page app: no server, no database, no accounts. Scheduled jobs extend the history in `data/`; the browser loads that snapshot and then asks NBP and Frankfurter for the latest fixing. Rate watches and the theme are kept in `localStorage`.

Repo docs: [.docs/architecture.md](https://github.com/dawidolko/Ratepulse-Platform-Solid/blob/main/.docs/architecture.md), [.docs/data-sources.md](https://github.com/dawidolko/Ratepulse-Platform-Solid/blob/main/.docs/data-sources.md).

## Folder structure

```text
.github/workflows/   deploy.yml, update-data.yml
.tools/scripts/      check-secrets, serve.mjs (static server), screenshots, brand assets
data/
  nbp/               a/ (table A history), a-recent.json, b-recent.json, c-recent.json, gold.json
  ecb/               one file per currency, recent.json
  meta.json          fetch times
lang/                pl.json, en.json
public/              CNAME, .nojekyll, icons, a11y panel, llms.txt, theme-init.js
scripts/
  fetch/             nbp.ts, ecb.ts, lib/
  build/             prerender.ts, inject.ts
src/
  routes.ts          route table shared by the app and the prerender step
  pages/             Today, History, Currency, Gold, Trip, Watch, Static
  components/        Chart, Sparkline, RangeBar, Pager, OnThisPage, Layout ...
  lib/               stats, cross rates, gold units, trip, watch, formatting, data loading
tests/               unit/ (Vitest), theme, interaction, layout, a11y, seo
```

## Routes

Polish at the root, English under `/en/`, both with the same English slugs: `/`, `/history/`, `/currency/<code>/`, `/gold/`, `/trip/`, `/watch/`, `/data/`, `/support/`, `/accessibility/`. Old Polish paths (`/historia/`, `/waluta/<code>/` and others in `LEGACY_PATHS`) get generated redirect pages.

## Prerender

`scripts/build/prerender.ts` writes one HTML file per page and language with title, description, canonical, hreflang, Open Graph, JSON-LD and a `noscript` fallback with real rates. It also writes `404.html`, `sitemap.xml`, `robots.txt` and copies `data/` into `dist/data/`.

## Data flow

```mermaid
flowchart LR
  N[NBP Web API<br>tables A, B, C, gold] --> J[scripts/fetch/*.ts]
  F[Frankfurter<br>ECB provider] --> J
  T[update-data.yml<br>cron 25 15 * * 1-5] --> J
  J --> D[data/*.json]
  D -->|commit if rates changed<br>+ gh workflow run| W[deploy.yml]
  W --> B[vite build + prerender -> dist/]
  B --> P[GitHub Pages]
  P --> U[Browser]
  N -.latest fixing, 6 s limit.-> U
  F -.latest fixing.-> U
```

Long histories always come from the snapshot; only the latest fixing is fetched live.

![About the data with the section list](https://raw.githubusercontent.com/dawidolko/Ratepulse-Platform-Solid/main/docs/screenshots/data-light.webp)
