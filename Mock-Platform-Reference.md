# Mock Platform Reference

`mock-server/server.js` is a small Node.js server with no dependencies. It simulates payments, wallets, a ledger, token vending, transaction history and a tenant web page. It is **not** a model of any real M-Paya system. Data is held in memory and is cleared on restart.

Start it alone with `npm run mock` (http://localhost:3456).

## Endpoints

| Method and path | Purpose |
| --- | --- |
| `GET /` | Tenant payment web page (used by the UI tests) |
| `GET /health` | Health check; also reports whether bug mode is on |
| `POST /api/v1/payments` | Create an M-Pesa payment |
| `POST /api/v1/payments/callback` | Late M-Pesa confirmation for a PENDING payment (admin token) |
| `POST /api/v1/tokens/purchase` | Buy an electricity token from the wallet |
| `GET /api/v1/wallets/{tenant_id}` | Wallet balance (currency KES) |
| `GET /api/v1/transactions/{tenant_id}` | Transaction history |
| `GET /api/v1/ledger/{tenant_id}` | Ledger entries with running balance |
| `POST /api/v1/test/reset` | Clear all data |

## Test hooks (mock only)

| Hook | Effect |
| --- | --- |
| Header `X-Mock-Gateway: down` | Gateway unavailable: 503, nothing recorded |
| Header `X-Mock-Gateway: timeout` | Payment stays PENDING (202), wallet not credited |
| Header `X-Mock-Vending: fail` | Token vending fails and reserved funds are released |
| Env `BUG_DOUBLE_LEDGER_CREDIT=1` | Re-introduces the double-ledger-credit defect |
| Env `PORT` | Change the listening port (default 3456) |

## Mock tokens (Bearer)

| Token | Role |
| --- | --- |
| `tenant-TEN001-token` | Tenant TEN001 |
| `tenant-TEN002-token` | Tenant TEN002 |
| `ops-admin-token` | Admin |
| `readonly-auditor-token` | Read-only auditor |

These are fake values that only exist in the mock.

## Business rules the mock enforces

- Amount: whole shillings from KSh 10 to KSh 150,000 per payment
- `tenant_id` looks like `TEN001`; `reference` is 6 to 20 characters, upper case letters and digits
- Payment method: `MPESA` only
- Meter number: 11 digits
- The M-Pesa reference is the idempotency key
- Token units use a flat KSh 25 per kWh
- Seed data: two tenants (TEN001, TEN002), both starting at KSh 0
