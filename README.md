# QA Engineering Lab

QA Engineering Lab is a hands-on project for learning QA automation and DevOps with InvenTree. The goal is to practice deploying a web application locally and on a remote server, designing and automating tests, and running those tests as part of a delivery pipeline.

This repository contains the test framework, built with TypeScript, Playwright Test, and Node.js. The application source lives in a separate repository, so the tests can be developed and run independently of the application build. [QaLab application repository](https://github.com/darmungandr-coder/QaLab)

## Why InvenTree

InvenTree is an open-source inventory management system for tracking parts, stock, purchases, sales, and manufacturing orders. It has a React and TypeScript frontend, a REST API built with Python, Django, and Django REST Framework, a database, and a background worker. This makes it possible to test the same workflow at multiple layers. For example, you can receive stock through the UI, check the updated quantity through the API, and verify the corresponding data in a test PostgreSQL database. [Upstream InvenTree project](https://github.com/inventree/InvenTree)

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

Start a local InvenTree instance, then install the dependencies and run the checks from the root of this repository.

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
