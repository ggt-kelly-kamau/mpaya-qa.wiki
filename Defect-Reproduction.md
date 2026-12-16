# Defect Reproduction

The assessment describes a defect where **one M-Pesa payment posts two ledger credits** while the wallet and transaction history show only one. Money-wise, the ledger says the tenant is owed twice what they paid.

The mock can re-introduce it:

```bash
npm run test:bug
```

This sets `BUG_DOUBLE_LEDGER_CREDIT=1` and runs the API project.

## Expected result

The reconciliation checks fail with messages such as:

```
ledger net must equal wallet balance
Expected: 2000, Received: 4000
```

Failing tests: API-02, API-13, API-14, API-17, API-18, FIN-01, FIN-02, FIN-04, FIN-07.

In the saved run (`results/run-2026-12-11-bug-mode.txt`): 9 failed, 33 passed. Every failure is a correct detection of the bug. In the normal run: 45 passed.

## Why the suite catches it

Checking only the HTTP response (201, correct body) would pass, because the API response looks right. The tests also call `expectWalletMatchesLedger()` after money moves. It compares the wallet balance with ledger credits minus debits and requires exactly one ledger entry per successful transaction, so a duplicated credit shows up immediately.
