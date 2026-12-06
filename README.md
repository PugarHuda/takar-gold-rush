# Takar Gold Rush Dossiers

Verification-first dossiers for historic Queensland gold mines, built from Telegraph's Gold Rush miners (goldrush-qld-history 6147, OathCast 6131): both figures shown, periods checked, dated rows summed against the site total, totals checked against the live size band, tenure and native title today, every finding traced to its record and the paid signal it came from.

Live: https://takar-telegraph.vercel.app/goldrush.html · API: `GET https://takar-telegraph.vercel.app/api/dossier?mine=Mount%20Morgan` (`&format=md`)

Split out of the Takar repository (https://github.com/PugarHuda/takar), where it runs with the rest of Takar (CI, live site, the shared second-opinion layer). Its parts:

| Part | Path |
|---|---|
| Dossier rules, 21 offline checks | [`lib/dossier.mjs`](./lib/dossier.mjs), [`lib/dossier.test.mjs`](./lib/dossier.test.mjs) |
| Builder (paid asks by registration id) | [`scripts/dossier-run.mjs`](./scripts/dossier-run.mjs), [`scripts/controller-run.mjs`](./scripts/controller-run.mjs) |
| On-demand API | [`api/dossier.js`](https://github.com/PugarHuda/takar/blob/main/api/dossier.js) (served from the main repo) |
| Nine dossiers (Markdown, PDF, provenance) | [`dossiers/`](./dossiers), signed JSON in [`receipts/`](./receipts) (`dossier-*.json`) |
| Page | [`goldrush.html`](./goldrush.html) |

Run: `npm install && npm test`; a live dossier: `node --env-file=.env scripts/dossier-run.mjs "Mount Morgan"`. Details: [JUDGE.md](https://github.com/PugarHuda/takar/blob/main/JUDGE.md), Mission 06.
