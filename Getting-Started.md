# Getting Started

## Requirements
- Node.js 18 or later (with npm) and Git
- Internet access once, to install packages and the Playwright browser
- Windows, macOS or Linux. No database, Docker or accounts needed.

## Install and run

```bash
git clone https://github.com/ggt-kelly-kamau/mpaya-qa-assessment.git
cd mpaya-qa-assessment
npm install
npx playwright install chromium   # only needed for the UI tests
npm test
```

| Command | What it does |
| --- | --- |
| `npm test` | All tests, API and UI |
| `npm run test:api` | API tests only |
| `npm run test:ui` | UI tests only |
| `npm run test:smoke` | Fast set of tests tagged `@smoke` |
| `npm run test:bug` | API tests with the double-ledger-credit defect switched on (see [Defect Reproduction](Defect-Reproduction)) |
| `npm run report` | Open the HTML report from the last run |
| `npm run mock` | Start only the mock platform on http://localhost:3456 |

Playwright starts the mock server automatically before the tests (see `webServer` in `playwright.config.ts`), so you do not need to start it yourself.

## Watching the UI tests
```bash
npx playwright test --project=ui --ui       # interactive UI mode with a timeline
npx playwright test --project=ui --headed   # visible browser
```

## Reports
- Console list output
- HTML report in `playwright-report/` (open with `npm run report`)
- JUnit XML in `test-results/junit.xml` for CI dashboards

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Executable doesn't exist` in UI tests | Run `npx playwright install chromium` |
| Port 3456 already in use | Use another port: `PORT=3457 npm test` (PowerShell: `$env:PORT=3457; npm test`) |
| `ENOENT ... package.json` | You are not in the project folder. `cd` into the cloned repo |
| Cannot download Chromium (restricted network) | Use installed Chrome: `PW_CHANNEL=chrome npm run test:ui` |
