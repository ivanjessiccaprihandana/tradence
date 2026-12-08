# Tradence

Forex trading journal that runs entirely in the browser. Traders log every trade, check it against their own trading rules, and see whether their strategy is actually profitable. No account or server is needed.

![Screenshot](docs/screenshot.png)

## Features

- **Landing page** at `/` and the journal app at `/app`.
- **Trade log:** pair, direction, entry, stop loss, take profit, exit, risk, confluence checklist, notes, and a screenshot. Trades can be created, edited, and deleted, with form validation.
- **Rule check per trade:** maximum risk %, minimum planned risk:reward, maximum entries per day, daily loss limit, and minimum number of confluences. The limits are configurable on the Rules page.
- **Dashboard and analytics:** balance and P&L, win rate, profit factor, average R:R, expectancy, maximum drawdown, an equity curve, and results broken down by symbol, session, and setup tag.
- **History** with search and outcome filter (win, loss, break even), and a **calendar** view of daily results.
- **Demo data:** load 24 realistic demo trades with one click.
- **Backup:** export the whole journal to JSON and import it again.
- **Light and dark theme.**
- Data is stored locally in the browser (localStorage and IndexedDB).

## Tech stack

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-build-646CFF?logo=vite&logoColor=white)
![Oxlint](https://img.shields.io/badge/lint-oxlint-orange)
![Node test runner](https://img.shields.io/badge/tests-node%3Atest-339933?logo=node.js&logoColor=white)

- React 19 and TypeScript, bundled with Vite
- No backend: browser storage only
- Unit tests for the trade calculations with the built-in Node.js test runner

## Local installation

Requirements: Node.js 22+ (the tests run TypeScript directly with `node --test`) and npm.

```bash
# 1. Clone
git clone https://github.com/ivanjessiccaprihandana/tradence.git
cd tradence

# 2. Install dependencies
npm install

# 3. Run the dev server
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173), then go to `/app` for the journal.

Other commands:

```bash
npm run build     # type-check and build to dist/
npm run preview   # serve the production build
npm run lint      # oxlint
npm test          # unit tests
```

## Demo account

No account is needed. Open the dashboard and click the demo-data button to load sample trades.

## Project structure

```
src/
  LandingPage.tsx        marketing page (/)
  EdgebookApp.tsx        journal app shell (/app): state, storage, views
  views/                 Dashboard, Journal, Trade form
  components/            charts, stat cards, sidebar, filters
  domain/journal.ts      trade calculation, statistics, rule checks, demo data
  utils/                 pip/RR/profit math, analytics, formatting, storage
  types/trade.ts         Trade and related types
tests/journal.test.ts    unit tests
```

## Author

**Ivan Dhany Jessicca Prihandana** · [GitHub @ivanjessiccaprihandana](https://github.com/ivanjessiccaprihandana)
