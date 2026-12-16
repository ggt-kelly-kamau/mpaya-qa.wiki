# Assumptions and Extending

## Assumptions
- Payment limits of KSh 10 to KSh 150,000 are assumed for the boundary tests.
- Amounts are whole Kenyan shillings (integers).
- The M-Pesa reference is the idempotency key: one reference creates at most one transaction.
- The mock uses a flat KSh 25 per kWh to compute token units.
- Authentication is a static bearer token per role.

## Using the suite for regression
1. Run `npm run test:smoke` on every pull request.
2. Run `npm test` nightly and before each release.
3. For every production defect, add a test named with its ticket ID so it cannot return unnoticed.

## Pointing the tests at a real environment
- Change `baseURL` in `playwright.config.ts` to the test environment and remove the `webServer` block.
- Replace the mock-only hooks (`X-Mock-Gateway`, `X-Mock-Vending`, the reset endpoint, the callback) with the M-Pesa sandbox and vending simulator controls, once available.
- Replace the static tokens in `tests/support/api-client.ts` with real test credentials, supplied through environment variables, never committed.
- Revisit the assumed limits and token rate against the real business rules.

## Adding a test
1. Pick an ID in the matching series (API-xx, FIN-xx, UI-xx).
2. Use the `api` fixture and the builders in `tests/support/test-data.ts`.
3. After any money movement, call `expectWalletMatchesLedger()`.
4. Add `@smoke` only if it belongs in the fast set.
