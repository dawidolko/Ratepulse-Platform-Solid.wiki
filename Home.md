# Ratepulse

![Ratepulse: a picture of the project above a band with its logo, its name and ratepulse.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Ratepulse-Platform-Solid/images/banner.jpg)

Ratepulse shows exchange rates and the price of gold with their history and context: how today's rate compares with the last 30, 90 or 365 days, how far a currency has moved this year, and what a holiday budget buys now compared with earlier. Złoty rates come from the National Bank of Poland (NBP); rates for other base currencies come from the European Central Bank (ECB) euro reference rates via the Frankfurter API.

The site is fully static and bilingual (Polish at `/`, English at `/en/`), with no accounts, ads or tracking. A scheduled job commits fresh snapshots to `data/`, and each visit also asks both sources for the latest fixing directly, falling back to the snapshot if that fails.

**Live site:** https://ratepulse.dawidolko.pl (Polish) and https://ratepulse.dawidolko.pl/en/ (English)

## Features

- **Today**: every rate with its change since the last fixing and its place in the 30, 90 or 365-day range
- **Any base currency**: the złoty from NBP table A, other bases as cross rates from the ECB euro rates; NBP table B for weekly rates of other currencies
- **Currency pages**: history, ranges, and NBP table C buy and sell rates with the spread
- **History** from 2002 (NBP) and 1999 (ECB), up to four currencies, as rate or percent change, kept in the URL
- **Gold** in PLN and EUR per gram and per troy ounce, from 2013
- **Trip calculator**: a budget or price at today's rate versus a month, half a year, a year or two years ago
- **Rate watch**: levels you set are highlighted when crossed; stored in your browser
- Source and fixing date on every screen, light and dark themes, an accessibility panel

The rates are reference rates for information only; banks and exchange offices apply their own rates.

![Exchange rates today in the light theme](https://raw.githubusercontent.com/dawidolko/Ratepulse-Platform-Solid/main/docs/screenshots/today-light.webp)

![Rate history of three currencies over five years](https://raw.githubusercontent.com/dawidolko/Ratepulse-Platform-Solid/main/docs/screenshots/history-dark.webp)

![Trip calculator comparing today with a year ago](https://raw.githubusercontent.com/dawidolko/Ratepulse-Platform-Solid/main/docs/screenshots/trip-light.webp)

## Tech stack

- SolidJS 1.9 with Vite 8, TypeScript 5
- Apache ECharts 6 (loaded only where a chart is drawn)
- Recursive variable font (`@fontsource-variable/recursive`, self-hosted subsets)
- A prerender script (`scripts/build/prerender.ts`) writes one HTML file per page and language
- Node 24 data jobs (`scripts/fetch/*.ts`, run directly by Node)
- ESLint 10 with `eslint-plugin-solid`, Prettier, Vitest, Playwright, `@axe-core/playwright`
- GitHub Actions and GitHub Pages

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
