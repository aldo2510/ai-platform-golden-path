# Repository instructions for GitHub Copilot

## Architecture
- Use TypeScript strict mode.
- Keep HTTP wiring separate from business logic and data access.
- Prefer small, cohesive modules and explicit types.
- Do not add a database, framework, or dependency unless the task requires it.

## Quality
- Add or update tests for every behavior change.
- Include positive, negative, and boundary cases where applicable.
- Keep `npm test` and `npm run build` passing.
- Use consistent error response shapes and appropriate HTTP status codes.

## Security
- Never hard-code, print, or commit credentials, tokens, personal data, or secrets.
- Validate untrusted input and avoid unsafe dynamic execution.
- Do not disable or bypass security controls to make a workflow pass.
- Explain security-sensitive trade-offs and request human review when needed.

## Documentation
- Update README.md when commands, endpoints, configuration, or behavior change.
- Update docs/architecture.md for material architecture changes.
- Document environment variables in `.env.example`; never put real values there.

## Pull requests
- Summarize the problem, solution, testing performed, risks, and follow-up work.
- Do not claim tests passed unless they were actually run.
