# Architecture — customer-api

## Context
A small REST API starter used to demonstrate an opinionated developer path.

## Components
- `src/app.ts`: Express application, routes, and sample in-memory data.
- `src/server.ts`: process entry point, port validation, and HTTP listener.
- `tests/app.test.ts`: route-level tests using Supertest and Vitest.
- `.github/workflows/ci.yml`: repeatable validation on pushes and pull requests.
- `.github/workflows/codeql.yml`: scheduled and change-triggered static analysis.
- `.github/copilot-instructions.md`: repository-specific AI assistance guidance.

## Request flow
Client -> Express route -> in-memory sample data -> JSON response.

## Operational notes
- `GET /health` is a basic process/application health endpoint, not a full dependency readiness check.
- Data is in memory and resets on process restart.
- No authentication, database, rate limiting, or deployment configuration is included.
- Add structured logs, metrics, tracing, readiness checks, and secrets management before production use.
