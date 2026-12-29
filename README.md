# Secure QA Framework

QA automation framework built with Playwright and TypeScript: E2E UI tests, API tests, and the test design behind them. Security and performance testing come next.

## What's here

- **Test design:** [test strategy](docs/test-strategy.md) and [10 written test cases](docs/test-cases.md) (login, cart, checkout on saucedemo)
- **E2E tests** (`e2e/`): login, inventory, cart, checkout. Page Object Model, fixtures, auth helper
- **API tests** (`api/`): users and auth endpoints. Schema validation, error handling, token-auth flows (DummyJSON)
- 36 tests total

## Run it

```bash
npm install
npx playwright install
npx playwright test
```

## Roadmap

| Phase | Focus | Status |
|-------|-------|--------|
| 1 | QA fundamentals: test strategy, test cases | ✅ Done |
| 2 | Automation: Playwright E2E + API | ✅ Done |
| 3 | Security testing (OWASP ZAP, Burp Suite) | ⏳ Next |
| 4 | Performance testing (k6) | ⏳ Planned |
| 5 | CI/CD (GitHub Actions) | ⏳ Planned |

## Author

Harout Parseghian · [github.com/haroutp](https://github.com/haroutp)
