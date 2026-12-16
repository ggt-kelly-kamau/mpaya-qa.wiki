# Test Catalogue

Tests marked **smoke** carry the `@smoke` tag. Parameterised tests expand into several runs.

## Payments API (`tests/api/payments.api.spec.ts`)

| ID | What it checks |
| --- | --- |
| API-01 (smoke) | Valid M-Pesa payment returns 201 SUCCESS with the correct response schema |
| API-02 (smoke) | The response matches a correctly processed transaction: wallet, history and ledger agree |
| API-03 | Each missing required field (`tenant_id`, `amount`, `payment_method`, `reference`) returns 400 and moves no money |
| API-04 | Wrong types or formats return 400: amount as string, decimals, tenant_id as number, bad reference, unsupported method, unknown extra field |
| API-05 | Amount boundaries: 9, 0 and -500 and 150001 are rejected; 10, 11, 149999 and 150000 are accepted |
| API-06 | Malformed JSON returns 400 INVALID_JSON |
| API-07 | Unknown tenant returns 404 |
| API-08 | Missing token returns 401 |
| API-09 | Invalid or expired token returns 401 |
| API-10 | A tenant cannot pay into another tenant's wallet (403) |
| API-11 | The read-only auditor role cannot create payments (403) |
| API-12 | A tenant cannot read another tenant's wallet or the ledger (403) |
| API-13 (smoke) | The same M-Pesa reference sent twice is processed once (409 on replay) |
| API-14 | Concurrent duplicate requests still credit only once |
| API-15 | Same amount with a different reference is a separate, valid payment |
| API-16 | Gateway unavailable returns 503, creates no transaction and no credit |
| API-17 | Gateway timeout leaves the payment PENDING and the wallet uncredited until confirmation |
| API-18 | Retrying after a timeout with the same reference does not double credit |
| API-19 | A timeout followed by a FAILED callback never credits the wallet |
| API-20 | A valid payment responds in under 1 second (mock baseline) |

## Wallet, ledger and token vending (`tests/api/wallet-ledger.api.spec.ts`)

| ID | What it checks |
| --- | --- |
| FIN-01 (smoke) | Assessment scenario: KSh 0, pay 2,000, buy a 1,200 token, end with KSh 800 |
| FIN-02 | A failed token vending does not deduct the wallet |
| FIN-03 | A token purchase above the balance is rejected with 422 |
| FIN-04 | Buying a token for the exact full balance leaves KSh 0 |
| FIN-05 | An invalid meter number is rejected before any deduction |
| FIN-06 | One tenant's payment never changes another tenant's balance |
| FIN-07 | Reconciliation holds after a mixed sequence of transactions |

## Tenant portal UI (`tests/ui/payment-flow.ui.spec.ts`)

| ID | What it checks |
| --- | --- |
| UI-01 (smoke) | Tenant pays KSh 1,500 and sees the success message, the new balance and a history row |
| UI-02 | An invalid amount shows a clear error and changes nothing |
| UI-03 | Re-submitting the same M-Pesa reference does not double the balance |

**Total:** 45 runs (42 API, 3 UI).
