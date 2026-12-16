# Postman Collection

The `postman/` folder has the core API scenarios as one YAML file per request: a reset request plus PAY-01 to PAY-14.

## Running it
1. Start the mock: `npm run mock`
2. In the Postman app, import the `postman/` folder
3. Run the requests in order, starting with `00 Reset mock data`

The collection assumes `base_url` is `http://localhost:3456`.

## Order matters
Requests build on each other. For example PAY-02 to PAY-04 check the wallet, history and ledger for the payment made in PAY-01.

## What it covers

| Request | Scenario |
| --- | --- |
| PAY-01 to PAY-04 | Valid payment, then wallet, history and ledger agree |
| PAY-05 | Duplicate reference replay (409, no second credit) |
| PAY-06 to PAY-09 | Missing amount, amount as string, negative amount, unsupported method (all 400) |
| PAY-10, PAY-11 | No token (401), other tenant's token (403) |
| PAY-12 | Gateway unavailable (503, nothing recorded) |
| PAY-13, PAY-14 | Gateway timeout (202 PENDING), wallet unchanged |

## Compared with the Playwright tests
The collection is a **smaller subset**. It does not cover amount boundaries, every missing field, malformed JSON, the auditor role, concurrent duplicates, retry after a timeout, response time, or the wallet and token-vending flows. The UI tests exist only in Playwright.
