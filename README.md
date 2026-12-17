# SQA Portfolio

![Playwright Tests](https://github.com/<saif-the-cypher>/sqa-portfolio/actions/workflows/playwright.yml/badge.svg)

This repository contains my hands-on Software Quality Assurance work, from
manual testing to test automation and CI/CD:

- **Manual testing:** test plan, test cases and bug reports for ParaBank and SauceDemo
- **API testing:** an exported Postman collection
- **Database testing:** SQL queries for data validation
- **Test automation:** Playwright (JavaScript) framework with Page Object Model and custom fixtures
- **Performance testing:** load, stress and spike tests with Apache JMeter
- **Security testing:** an OWASP Top 10 based checklist and report on OWASP Juice Shop
- **CI/CD:** a GitHub Actions pipeline that runs the Playwright tests on every push

It demonstrates test design techniques (EP/BVA), professional bug reporting,
API testing, SQL validation, automation framework design, performance analysis
and basic security testing from a QA perspective.

**Author:** Muhammad Saifullah

## Tools and technologies

| Area | Tools |
|---|---|
| Test management and bugs | Jira |
| API testing | Postman |
| Database | MySQL |
| Browser debugging | Chrome DevTools |
| Automation | Playwright, JavaScript (Node.js), Page Object Model, fixtures |
| Performance | Apache JMeter 5.6.3 |
| Security practice | OWASP Juice Shop, Docker |
| Version control and CI/CD | Git, GitHub, GitHub Actions |

## Test environments

| Application | Used for |
|---|---|
| ParaBank (parabank.parasoft.com) | Manual testing, API testing |
| SauceDemo (saucedemo.com) | Manual testing, automation practice |
| Toolshop (practicesoftwaretesting.com) | Playwright automation project |
| JSONPlaceholder (jsonplaceholder.typicode.com) | Performance testing (public practice API) |
| OWASP Juice Shop (local, Docker) | Security testing (intentionally vulnerable app) |

Platform: Windows 10/11, Google Chrome.

## Repository structure

```text
sqa-portfolio/
├── .github/workflows/
│   └── playwright.yml          # CI pipeline
├── Manual-Testing/             # test plan, test cases, bug reports
├── API-Testing/                # Postman collection
├── SQL/                        # database testing queries
├── Automation-Testing/
│   └── sqa-automation-project/
│       ├── pages/              # page objects
│       ├── fixtures/           # custom fixtures
│       ├── tests/              # Playwright specs
│       └── playwright.config.js
├── Performance-Testing/        # JMeter plans (.jmx), screenshots, report
└── Security-Testing/           # checklist, report, screenshots
```

## Project highlights

### Test automation (Playwright)
- Covers authentication (valid, invalid, empty fields, logout), registration,
  product search, add and remove from cart, and profile update.
- Uses the Page Object Model, custom fixtures, hooks, and environment
  variables for configuration.
- Runs on Chromium, Firefox and WebKit, with screenshots, video and traces
  captured on failure and an HTML report generated on every run.

### CI/CD (GitHub Actions)
Push code, then GitHub Actions installs dependencies, installs the Playwright
browsers, runs the tests, and uploads the HTML report as a downloadable artifact.

### Performance testing (JMeter)
Load, stress (10 → 25 → 50 users) and spike tests against a public practice API.
- Throughput peaked at 25 users and fell at 50, indicating saturation.
- Estimated safe capacity from my test setup: about 25 concurrent users.
- Includes analysis of average, median, 95th and 99th percentile response
  times and error rates against defined targets.

### Security testing (OWASP Juice Shop)
15 documented test cases covering SQL injection, XSS, broken access control,
weak passwords, authentication and session management, with evidence
screenshots and recommendations. Run only against a local training
application.

## How to run the automation tests

```bash
cd Automation-Testing/sqa-automation-project
npm ci
npx playwright install
npx playwright test
npx playwright show-report
```

## Notes
- All testing was performed on practice applications built for that purpose.
  No production system was tested.
- Some automation tests rely on public demo sites, which can be slow or change
  over time, so occasional failures may come from the site rather than the tests.