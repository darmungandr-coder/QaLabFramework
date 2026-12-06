# QA Engineering Lab

I started this project to learn how to build a test automation framework from scratch. I use Playwright Test and TypeScript to check InvenTree through its web UI and REST API. As the framework grows, I want to take a change all the way from a local regression test to a deployment check in CI.

## Why InvenTree

InvenTree tracks parts, stock, and orders. I maintain a fork so I can change a workflow, introduce a regression on purpose, and see whether the tests explain what broke. The fork contains the application I deploy. This repository contains the tests I run against it. [QaLab application fork](https://github.com/darmungandr-coder/QaLab) · [Upstream InvenTree](https://github.com/inventree/InvenTree)

For example, receiving five units of a part should increase its stock by five. That gives me a scenario to design across layers: record the receipt in the browser, read the quantity back through the API, and investigate the Python/Django backend if the values disagree. Later I can use k6 to measure how quickly the API returns that quantity under load and run the same functional checks after a deployment.

## Local and remote environments

- **Local environment.** Develop and debug tests, explore the API, and reproduce defects with controlled test data. The current Playwright configuration expects InvenTree to be running at `http://localhost:8000`.
- **Remote lab environment.** Practice deploying to Linux, configuring networking, and verifying the application after updates. InvenTree provides Docker Compose configurations for development and server deployments. The server configuration includes PostgreSQL, a web server, a background worker, and Caddy as a reverse proxy. To run the tests against a remote deployment, set Playwright's `baseURL` to that environment's address. [InvenTree Docker documentation](https://docs.inventree.org/en/latest/start/docker/)

## Current test coverage

| Area | Coverage |
| --- | --- |
| UI smoke tests | Verify that the login page loads and displays the username and password fields. |
| API smoke tests | Verify that `GET /api/system/health/` returns HTTP 200. |
| Login UI tests | Check the login form, switching to email sign-in, and rejection of credentials for a nonexistent account. |
| Dashboard UI tests | Cover navigation, search, notifications, widgets, and signing out. |

The smoke checks are in [tests/smoke](tests/smoke), and the functional UI tests are in [tests/ui](tests/ui). The login and dashboard page objects are in [src/pages](src/pages), and the shared sign-in fixture is in [src/fixtures](src/fixtures). [Playwright E2E conventions](docs/conventions/playwright-e2e.md)

## Running the tests

Start the InvenTree application at `http://localhost:8000`. From the root of QaLabFramework, install the Node.js dependencies and Chromium, then run the checks:

```bash
npm ci
npx playwright install chromium
npm run test:smoke
npm test
```

`npm run test:smoke` runs the UI and API smoke checks. `npm test` runs the full suite. For scenarios that require sign-in, set `INVENTREE_USERNAME` and `INVENTREE_PASSWORD` for a test account in the environment or in `.env.local`. Playwright skips tests that use the sign-in fixture when these values are missing. Git ignores `.env.local`.

## Learning goals

| Area | What to practice |
| --- | --- |
| QA processes | Identify risks in inventory workflows, design positive and negative test cases, prepare test data, and write bug reports with reproduction steps. |
| Test automation | Extend UI and API coverage to workflows involving parts, stock, and orders. Create test data through the API and verify it in PostgreSQL. |
| Performance testing | Measure throughput, p95 response time, and error rates for catalog reads under different loads in a dedicated test environment. |
| CI/CD | Configure GitHub Actions to run smoke checks on pull requests, retain test reports, and verify deployments. |
| DevOps | Deploy InvenTree to a remote Linux server with Docker Compose, configure environment variables, inspect logs, and practice updating the application and restoring data. |
| Python fundamentals | Write a small script that calls the REST API, parses JSON, and handles errors. Trace a request from its URL route to the data model in the Django source. |
