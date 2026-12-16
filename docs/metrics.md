# Golden Path — Developer Experience indicators

## Measurement principle
Capture a baseline for the existing/manual process, then capture the same events for services created from the Golden Path. Compare equivalent service types and report sample size, median, and p90 where possible. Targets below are suggested starting hypotheses for a classroom pilot, not universal industry benchmarks.

## KPI definitions

| KPI | Definition / formula | Data source | Initial target (pilot) |
|---|---|---|---|
| Time to create service | `repository_ready_at - request_started_at`, in minutes. Define “ready” as repository created, starter code present, and README available. | Timestamped lab log / repository events | Median <= 15 min |
| Time to first green CI | `first_successful_ci_at - repository_created_at`, in minutes | GitHub Actions workflow runs | Median <= 10 min after first push |
| Golden Path standards compliance | `required_controls_passed / required_controls_total * 100` per repository; report average and number of repos at 100% | Checklist or automated policy checks | >= 90% in pilot; 100% for mandatory controls before production |
| Initial quality / first-pass success | `services with tests AND build passing on first CI run / services created * 100` | First CI run per generated repository | >= 80% in pilot |
| Golden Path adoption | `new eligible services created from template / all new eligible services * 100` over period | Template usage / service catalog | >= 70% after rollout stabilizes |

## Measurement rules
1. Agree on start/end event definitions before the lab.
2. Record every attempt, including failures; do not omit unsuccessful runs.
3. Use the same inclusion rules for baseline and Golden Path.
4. Separate human time from elapsed time if the lab includes waiting for reviews or runners.
5. Report sample size (`n`) and median; avoid strong claims from tiny samples.
6. Do not collect source code, prompts, or personal data to calculate these metrics.

## Pilot protocol
- Run at least 3 manual creations and 3 template-based creations if class size permits.
- Capture the five KPIs in `metrics/metrics.csv`.
- Compare baseline vs Golden Path and explain any trade-offs.
- If automation is not available for a metric, record it manually and mark the collection method.

## Suggested additional metrics
- PR cycle time: PR opened to merged.
- CI failure rate: failed CI runs / all CI runs.
- Deployment frequency and change failure rate once deployment is added.
- Developer satisfaction: short, anonymous 1–5 pulse survey.

## Important
The starter workflows validate tests/build and run CodeQL. A passing pipeline does not certify production readiness. Standards compliance should be backed by explicit, version-controlled controls and organization rulesets.
