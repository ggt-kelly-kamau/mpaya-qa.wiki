# Architecture

```
tests/
  api/   payments.api.spec.ts, wallet-ledger.api.spec.ts
  ui/    payment-flow.ui.spec.ts   (Page Object pattern)
  support/
    api-client.ts   PlatformApi client and mock tokens
    fixtures.ts     `api` fixture, response-shape check, wallet-vs-ledger check
    test-data.ts    builders for unique M-Pesa references and payment bodies
mock-server/
  server.js         dependency-free Node.js mock platform
  public/           the tenant payment web page used by the UI tests
postman/            Postman collection (YAML, one file per request)
results/            saved console output of two runs
playwright.config.ts
```

## Design choices

- **One API client.** `PlatformApi` wraps every endpoint, so tests read as scenarios instead of HTTP plumbing.
- **Clean data per test.** A fixture resets the mock before every test, so tests do not depend on each other and can run in any order.
- **Unique references.** Test-data builders create a fresh M-Pesa reference for each payment, which matters because the reference is the idempotency key.
- **Financial invariant check.** `expectWalletMatchesLedger()` asserts that the wallet balance equals ledger credits minus debits, and that every successful transaction has exactly one ledger entry. It runs after every money movement, which is how the suite catches the double-credit defect.
- **Traceability.** Test titles carry IDs (API-xx, FIN-xx, UI-xx) that match the written assessment report.
- **Tags.** `@smoke`, `@regression`, `@api` and `@ui` let CI run a quick set on every pull request and the full set before a release.

## Projects
`playwright.config.ts` defines an `api` project and a `ui` project. The API tests use Playwright's request client with no browser; the UI tests drive Chromium.
