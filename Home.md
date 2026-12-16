# M-Paya QA Assessment: Test Automation

This repository holds automated tests for a **tenant payment workflow**: a tenant pays rent or utilities by M-Pesa, the payment credits a wallet, a ledger entry is posted, and the tenant can spend the wallet on an electricity token.

Everything runs against a **local mock platform** that ships in the repo. No real M-Paya system, account or network access is needed.

**At a glance**
- 45 automated tests: 42 API and 3 UI, built with Playwright and TypeScript
- A Postman collection with the core API scenarios
- A switch that re-introduces a double-ledger-credit defect, to prove the suite catches it

## Pages

| Page | What you will find |
| --- | --- |
| [Getting Started](Getting-Started) | Install, run, troubleshoot |
| [Architecture](Architecture) | How the pieces fit together |
| [Test Catalogue](Test-Catalogue) | Every test ID with a short description |
| [Mock Platform Reference](Mock-Platform-Reference) | Endpoints, hooks, tokens, business rules |
| [Defect Reproduction](Defect-Reproduction) | The double-ledger-credit bug and how the suite catches it |
| [Postman Collection](Postman-Collection) | Using and understanding the collection |
| [Assumptions and Extending](Assumptions-and-Extending) | Assumed rules and how to point the tests at a real environment |

## Quick start

```bash
git clone https://github.com/ggt-kelly-kamau/mpaya-qa-assessment.git
cd mpaya-qa-assessment
npm install
npx playwright install chromium
npm test
```

Author: Kelly Kamau. The mock platform does not represent any real M-Paya system.
