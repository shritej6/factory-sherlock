# Tests

The tests live next to the code they test. This page lists where each suite is and how to run it from the repository root.

| Suite | Location | Tool | What it covers | Size |
|-------|----------|------|----------------|------|
| Backend unit | [backend/tests/unit](../backend/tests/unit) | pytest | State machines, quality rules, simulation, investigation rules (including the R7 CUSUM arithmetic), login throttle, body caps, CSV parsing, MySQL error mapping; no database | 254 tests in 13 files |
| Backend API | [backend/tests/api](../backend/tests/api) | pytest, FastAPI TestClient | Every API module against MySQL: authentication and roles, validation, duplicates (409), legal and illegal transitions, transactions and rollback, pagination, CSV import, overdue check | 174 tests in 16 files |
| Backend integration | [backend/tests/integration](../backend/tests/integration) | pytest | CHECK, UNIQUE, ENUM, and foreign key enforcement, indexes, and all fourteen SQL files against simulated data | 53 tests in 6 files |
| Frontend | `frontend/src/**/*.test.ts(x)` | Vitest, Testing Library | Components, hooks, and chart transforms | 118 tests in 25 files |
| End-to-end | [frontend/e2e](../frontend/e2e) | Playwright | Login, investigation on CNC-03, traceability and quarantine, role gating, SQL explorer, through the real frontend, backend, and MySQL | 9 tests in 5 files |

The test matrix that maps each requirement to its tests and results is [docs/testing/test-matrix.md](../docs/testing/test-matrix.md). The strategy is in [docs/testing/testing-strategy.md](../docs/testing/testing-strategy.md).

## Before you run them

Follow "Getting started" in the [README](../README.md): create `.env`, start MySQL (`make db-init` once, then `make db-start`), and install the dependencies. The backend tests use the separate `factory_sherlock_test` database, which the setup script creates; they empty its tables, so never point them at the development database.

## Commands

From the repository root:

```bash
make test-backend      # all backend tests (unit, API, integration); MySQL must be running
make test-frontend     # Vitest
make lint              # Ruff, mypy strict, ESLint, TypeScript
```

One backend layer at a time:

```bash
cd backend
uv run pytest tests/unit           # no database needed
uv run pytest tests/api
uv run pytest tests/integration
```

End-to-end tests need the demo scenario loaded. Playwright starts its own backend on port 8013 and frontend on port 5183:

```bash
make reset-demo
cd frontend
pnpm exec playwright install chromium   # once
pnpm test:e2e
```

More options for the end-to-end suite are in [frontend/e2e/README.md](../frontend/e2e/README.md).

## Continuous integration

The same suites run in GitHub Actions on every push and pull request: Backend CI (pytest against a MySQL 8.4 service container), Frontend CI (lint, typecheck, Vitest, build), and End-to-End (Playwright against a seeded database). The workflows are in [.github/workflows](../.github/workflows).
