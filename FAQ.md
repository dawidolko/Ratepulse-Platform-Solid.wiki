# FAQ

### When is the data updated?
`update-data.yml` runs at cron `25 15 * * 1-5` (15:25 UTC on working days), after the ECB fixing. It only commits and deploys when rates changed; a run that only updates fetch times in `data/meta.json` commits nothing. On top of that, each visit asks NBP and Frankfurter for the latest fixing.

### What happens if the live API calls fail?
The page shows the committed snapshot and says so. Live calls have a six second limit.

### Do I need an API key?
No. NBP and Frankfurter are public and keyless.

### Which Node version?
24 or newer. The fetch and prerender scripts are TypeScript files run directly with `node`, which needs Node's built-in type stripping.

### Why do the browser tests not hit the real APIs?
The browser suites block live API calls, so they run against the committed snapshot and give the same result offline.

### Which port does the preview use?
`npm run serve` serves `dist/` on port 4173. The browser test runner starts the same server on 4173 if `TEST_BASE_URL` is not set.

### Why are Polish pages at English URLs?
Both languages use the same English slugs (`/history/`, `/en/history/`). Old Polish paths like `/historia/` or `/waluta/eur/` redirect through generated static pages.

### Can I use these rates for transactions?
No. They are NBP and ECB reference rates for information. Banks and exchange offices apply their own rates.

### How far back does history go?
NBP history from 2002, ECB from 1999, gold from 2013, as stated in the README.
