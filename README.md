# AI Platform Golden Path — Customer API Template

A reusable **Golden Path** for bootstrapping a small REST microservice with consistent engineering practices. This repository is designed for a hands-on Platform Engineering / AI-assisted development lab: developers start from a working service, receive repeatable CI and static analysis, use repository-specific Copilot guidance, and measure the experience with Developer Experience (DevEx) indicators.

> **Status and scope:** educational starter, not a production-ready platform. The API uses in-memory sample data. Review security controls, pin GitHub Actions to full commit SHAs, add ownership and repository rulesets, and implement authentication, persistence, observability, and deployment before production use.

## What this template provides

### 1. Sample REST API

The service is implemented with **Node.js 22+, TypeScript (strict mode), and Express**.

| Endpoint | Purpose | Example response |
|---|---|---|
| `GET /health` | Basic application health endpoint | `{"status":"ok","service":"customer-api"}` |
| `GET /customers` | Returns two example customers from in-memory data | `{"data":[...]}` |
| Any unknown route | Consistent not-found response | `{"error":{"code":"NOT_FOUND","message":"Resource not found"}}` |

The data is illustrative only and resets whenever the process restarts. There is no database, authentication, authorization, input-writing endpoint, rate limiting, or production readiness probe.

### 2. Automated quality checks

- **Vitest** runs the automated test suite.
- **Supertest** exercises HTTP endpoints without requiring a separately running server.
- Tests cover the health endpoint, the customer list, and unknown routes.
- **TypeScript** compiles the application with strict checks.

Useful commands:

```bash
npm install        # install dependencies
npm test           # run tests once
npm run test:watch # run tests in watch mode
npm run build      # compile TypeScript into dist/
npm start          # run the compiled service
npm run dev        # run in development mode with reload
```

### 3. GitHub Actions CI

Workflow: [`.github/workflows/ci.yml`](.github/workflows/ci.yml)

Runs on pushes to `main`, pull requests, and manual dispatch. It checks out the repository, sets up Node.js 22, installs dependencies, runs tests, and builds the application. The workflow uses read-only repository permissions and cancels redundant runs for the same ref.

### 4. CodeQL static analysis

Workflow: [`.github/workflows/codeql.yml`](.github/workflows/codeql.yml)

Runs on pushes to `main`, pull requests, a weekly schedule, and manual dispatch. It analyzes JavaScript/TypeScript with GitHub CodeQL. Availability and results depend on repository settings, permissions, and GitHub plan/organization policies. A successful CodeQL run is one security signal, not a guarantee that the application is secure.

### 5. AI-assisted development guidance

File: [`.github/copilot-instructions.md`](.github/copilot-instructions.md)

Provides repository-specific guidance for GitHub Copilot and AI-assisted coding: follow TypeScript strict mode and modular design; add tests for behavior changes; keep tests and builds passing; protect secrets and personal data; explain security-sensitive trade-offs; update documentation; and accurately report validations performed. These instructions guide AI behavior but do not replace automated enforcement or human review.

### 6. Pull request and issue templates

- [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) prompts contributors to document changes, validation, risk, rollout, and follow-up work.
- [`.github/ISSUE_TEMPLATE/feature_request.md`](.github/ISSUE_TEMPLATE/feature_request.md) captures the problem, expected outcome, acceptance criteria, and security/operational considerations.

### 7. Architecture and configuration documentation

- [`docs/architecture.md`](docs/architecture.md) describes application components, request flow, and operational limitations.
- [`tsconfig.json`](tsconfig.json) defines strict TypeScript compilation and the build output directory.
- [`.env.example`](.env.example) documents the configurable `PORT` variable without real secrets.
- [`.gitignore`](.gitignore) excludes dependencies, build output, coverage, and environment files from Git.

### 8. Developer Experience (DevEx) metrics

Definitions and collection guidance: [`docs/metrics.md`](docs/metrics.md). CSV capture files: [`metrics/metrics.csv`](metrics/metrics.csv) and [`metrics/metrics-data-dictionary.csv`](metrics/metrics-data-dictionary.csv).

| Indicator | Definition | Suggested pilot target |
|---|---|---:|
| Time to create service | Request start to repository and starter code ready | Median ≤ 15 min |
| Time to first green CI | Repository creation to first successful CI after initial push | Median ≤ 10 min after first push |
| Golden Path standards compliance | Required controls passed / required controls total × 100 | ≥ 90% in pilot; mandatory controls 100% before production |
| First-run quality | Services whose tests and build pass on first CI run / services created × 100 | ≥ 80% in pilot |
| Golden Path adoption | Eligible new services created from the template / all eligible new services × 100 | ≥ 70% after rollout stabilizes |

**These targets are hypotheses for a classroom pilot, not measured outcomes or universal benchmarks.** Establish a baseline with the existing/manual process, compare equivalent runs, record failed attempts, and report sample size and median/p90 where possible. The CSV files are capture sheets; they do not automatically collect metrics.

## Repository map

```text
.
├── .github/
│   ├── copilot-instructions.md       # AI coding guidance
│   ├── PULL_REQUEST_TEMPLATE.md      # PR checklist
│   ├── ISSUE_TEMPLATE/feature_request.md
│   └── workflows/
│       ├── ci.yml                    # tests + build
│       └── codeql.yml                # static security analysis
├── docs/
│   ├── architecture.md               # architecture and limitations
│   └── metrics.md                    # DevEx KPI definitions and protocol
├── metrics/
│   ├── metrics.csv                   # measurement capture sheet
│   └── metrics-data-dictionary.csv   # CSV field definitions
├── src/
│   ├── app.ts                        # Express app and routes
│   └── server.ts                     # process entry point
├── tests/app.test.ts                 # HTTP tests
├── .env.example                      # example configuration
├── .gitignore
├── package.json                      # scripts and dependencies
├── tsconfig.json                     # TypeScript settings
└── README.md
```

## Run the Golden Path locally

### Prerequisites

- Node.js 22 or newer and npm
- Git
- Optional: VS Code and GitHub Copilot

### Install and validate

```bash
git clone https://github.com/aldo2510/ai-platform-golden-path.git
cd ai-platform-golden-path
npm install
npm test
npm run build
npm start
```

By default, the API listens on port `3000`. Try it in another terminal:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/customers
```

For local development with automatic reload, run `npm run dev`. Set a different port with `PORT=3001 npm run dev`.

## Use this repository as a GitHub template

1. Open the repository's **Settings**.
2. Enable **Template repository**.
3. For a new service, click **Use this template** and create a new repository.
4. Update service naming, API routes, owners, documentation, and tests.
5. Configure branch protection or organization rulesets to require pull requests, reviews, and successful CI checks.
6. Confirm Actions permissions and CodeQL availability under your organization's policies.
7. Add production-specific security, observability, deployment, and runtime controls as needed.

## Suggested lab exercise

1. Run the sample API locally and execute tests/build.
2. Create a repository from the template.
3. Add a new endpoint and tests, using Copilot instructions as guardrails.
4. Open a pull request and review the PR checklist and CI result.
5. Inspect CodeQL and discuss what it detects and what it cannot guarantee.
6. Measure manual service creation and template-based creation using the CSV sheets.
7. Compare the five DevEx indicators and present findings with sample size and limitations.

## Known limitations and production checklist

This template intentionally stays small. Before production use, consider database persistence and validation; authentication, authorization, rate limiting, and threat modeling; structured logs, metrics, tracing, health checks, and alerting; dependency/secret/container/infrastructure scanning; pinned GitHub Actions and supply-chain controls; branch protection, CODEOWNERS, reviews, and least privilege; deployment environments, approvals, rollback, and release strategy; and runbooks, SLOs, and service ownership.

A passing build, tests, or CodeQL analysis does not by itself certify production readiness.

## License

No license is included in this starter. Add the license approved for your project before redistributing it.
