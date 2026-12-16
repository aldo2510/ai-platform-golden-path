# AI Platform Golden Path — Customer API

Reusable starter for an AI-assisted microservice developer path: Node.js + TypeScript + Express, automated tests, GitHub Actions CI, CodeQL, Copilot instructions, PR/Issue templates, architecture notes, and Developer Experience metrics.

> **Scope:** training-ready starter. Review action versions, pin actions to full commit SHAs, configure repository rulesets, owners, secrets, and environment-specific controls before production use.

## What is included

- REST API: `GET /health` and `GET /customers`.
- TypeScript strict configuration.
- Vitest + Supertest automated tests.
- GitHub Actions CI workflow for test and build.
- CodeQL analysis workflow.
- `.github/copilot-instructions.md` for repository-specific AI guidance.
- Pull request and feature request templates.
- Architecture documentation.
- Five DevEx metrics, definitions, pilot targets, and CSV capture sheets.

## Requirements

- Node.js 22.x and npm 10+
- Git
- GitHub repository with Actions enabled
- VS Code + GitHub Copilot (optional)

## Run locally

```bash
npm install
npm test
npm run build
npm start
```

Then visit `http://localhost:3000/health` or `http://localhost:3000/customers`.

`npm install` creates `package-lock.json`; commit it. CI uses `npm ci`, which requires the lockfile to be present and consistent with `package.json`.

## Turn this into a template

1. In repository **Settings**, enable **Template repository**.
2. Set organization rulesets / branch protection: require PRs, review, and required CI checks.
3. Use **Use this template** to create new service repositories.
4. Adapt ownership, naming, security, observability, and deployment standards.

The Copilot instructions help AI tooling follow conventions; they are not security controls. Enforce requirements with CI, rulesets, and approved platform controls.

## Developer Experience (DevEx) indicators

See [`docs/metrics.md`](docs/metrics.md) and capture results in [`metrics/metrics.csv`](metrics/metrics.csv).

| Indicator | Suggested pilot target (hypothesis) |
|---|---:|
| Time to create service | Median <= 15 minutes |
| Time to first green CI | Median <= 10 minutes after first push |
| Golden Path standards compliance | >= 90% for pilot; mandatory controls 100% before production |
| First-run quality (tests and build pass on first CI run) | >= 80% |
| Golden Path adoption | >= 70% after rollout stabilizes |

These are proposed pilot targets, not measured outcomes or universal benchmarks. Capture a manual baseline and compare equivalent runs, reporting sample size and median/p90 where possible.

## Limitations

- Customer data is in-memory example data; it resets on restart.
- No database, authentication, deployment, rate limiting, or production observability is included.
- A passing build, tests, or CodeQL workflow does not by itself certify production readiness.


