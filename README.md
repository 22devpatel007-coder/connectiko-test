# Connectiko End-to-End Test Suite

Connectiko Test is a browser-based end-to-end automation suite for validating key Connectiko user and feature workflows. It is built with JavaScript and Playwright Test and uses the Page Object Model to keep test scenarios separate from page interactions.

This repository contains the automation framework and tests; it does not contain the Connectiko application.

## Coverage

The current suite includes browser tests for:

- User login and signup, including email OTP verification through Yopmail.
- QR code creation, customization, saving, and opening the generated link.
- Lead form configuration and saving.
- Appearance customization and confirmation that the card preview opens.
- Digital card public form submission, download, lead capture, and wallet redirect.
- A multi-feature journey covering login, QR creation, lead forms, and appearance settings.

Tests interact with configured application environments and may create or update account data. Use accounts and environments approved for automated testing. Avoid running write or signup flows against production unless explicitly authorized.

## Technology

- Node.js 24 or newer
- JavaScript (CommonJS)
- Playwright Test
- Chromium
- dotenv for local environment configuration

## Project Structure

```text
.
├── docs/                 # Engineering and test-design guidance
├── pages/                # Page Object Model classes
├── tests/
│   ├── auth/             # Login and signup scenarios
│   ├── e2e/              # End-to-end user journeys
│   └── events/           # QR, lead form, appearance, and card form scenarios
├── utils/                # Shared test helpers, including OTP retrieval
├── .env.example          # Environment variable template
├── package.json          # Dependencies and npm scripts
└── playwright.config.js  # Environment and browser test configuration
```

Generated test results and reports are written to `test-results/` and `reports/`. These are local artifacts and are excluded from version control.

## Test Architecture

```mermaid
flowchart TD
    Dev[Developer or CI] --> Runner[Playwright Test Runner]
    Runner --> Config[playwright.config.js]
    Config --> Env[Environment variables]
    Config --> Chromium[Chromium browser]
    Runner --> Specs[Test specifications]
    Specs --> Pages[Page Objects]
    Specs --> Helpers[Shared utilities]
    Pages --> App[Connectiko application]
    Helpers --> Mail[Yopmail OTP inbox]
    Runner --> Results[test-results: traces, screenshots, video]
    Runner --> Report[reports: HTML report]
```

## Getting Started

### 1. Install dependencies

Use Node.js 24 or newer, then install the project dependencies:

```bash
npm install
```

Install the Chromium browser used by the configured Playwright project:

```bash
npx playwright install chromium
```

### 2. Configure an environment

Copy `.env.example` to `.env` and set the target environment and its base URL:

```env
TEST_ENV=dev
BASE_URL_DEV=https://your-dev-host
BASE_URL_STAGE=
BASE_URL_PROD=
```

`TEST_ENV` selects `dev`, `stage`, or `prod`. The matching `BASE_URL_<ENV>` value is required; the test runner stops with an error if it is missing.

Set the credentials required by the scenarios you plan to run:

```env
APP_USERNAME=
APP_PASSWORD=
TEST_USER_PASSWORD=
```

- `APP_USERNAME` and `APP_PASSWORD` are used by tests that sign in to an existing account.
- `TEST_USER_PASSWORD` is used by the signup scenario.
- Signup generates a unique `@yopmail.com` address and retrieves its OTP from Yopmail.
- For Stage environments protected by Nginx Basic Auth, set both `STAGE_NGINX_USER` and `STAGE_NGINX_PASS`.

The `.env` file contains local configuration and secrets; do not commit it. The complete variable template is in `.env.example`.

## Running Tests

Run all tests against the environment selected in `.env`:

```bash
npm test
```

Select an environment directly with the corresponding npm script:

```bash
npm run test:dev
npm run test:stage
npm run test:prod
```

The scripts set `TEST_ENV`; the corresponding base URL and any required credentials must still be configured in `.env`.

Run tagged subsets:

```bash
npm run test:smoke
npm run test:regression
npm run test:integration
```

Tag-based scripts use Playwright's `--grep` filter. They run tests whose titles contain the matching tag; check the current spec titles before relying on a filtered command.

Open Playwright's interactive test UI:

```bash
npm run test:ui
```

View the HTML report after a run:

```bash
npm run report
```

## Configuration and Diagnostics

The Playwright configuration in `playwright.config.js`:

- Runs tests from `tests/` in Chromium.
- Enables parallel execution.
- Sets a 30-second test timeout, 5-second assertion timeout, and explicit action/navigation timeouts.
- Retains traces, screenshots, and video when tests fail.
- Generates an HTML report under `reports/`.
- In CI, forbids focused tests, retries failures twice, and limits workers to two.

For troubleshooting, inspect the HTML report and the corresponding artifacts under `test-results/`. Test-specific failure screenshots may also be written to `screenshots/`.

## Contributing Tests

- Place specifications under the relevant `tests/` category and reuse existing page objects in `pages/`.
- Keep environment URLs and credentials in `.env`; do not hardcode secrets.
- Prefer accessible Playwright locators such as `getByRole`, `getByLabel`, and `getByPlaceholder`.
- Keep tests isolated and assert the resulting user-visible behavior.
- Use the project guidance in `docs/AI_PLAYWRIGHT_ENGINEERING_GUIDE.md` and `docs/code-rule.md` for detailed conventions.

## License

No license is specified in this repository.
