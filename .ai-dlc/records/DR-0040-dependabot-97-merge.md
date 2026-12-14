<!-- ai-dlc:link-check-ignore-file -->

# Decision Record — Dependabot dev-dependencies group (#97) merge

Trivial-tier dependency unit, recorded by the orchestrator under the maintainer's standing
authorization for Dependabot backlog work. Merging to `main` also triggers the Pages deploy, so
this covers Gate 3 and the coupled Gate 4 publish.

## Machine fields

| Field | Value |
| --- | --- |
| `decision_id` | DR-0040 |
| `transition` | `construction-to-merge` (coupled `to-operations` Pages publish authorized in the same action) |
| `chosen_option` | `approve` |
| `target` | `main` |
| `unit_of_work` | #97 (dev-dependencies group): @testing-library/user-event 14.6.14 → 14.6.15, @types/node 26.6.11 → 26.6.12, jsdom 31.0.1 → 31.2.0, vite 8.4.1 → 8.4.2. No source changes. |
| `rationale` | Minor/patch dev-only bumps; lockfile changes are the transitive moves these ranges require (rolldown 1.4.0, jsdom's parse5/tough-cookie/undici/whatwg-url/bcp-47 deps), all from registry.npmjs.org. `npm run lint`, `typecheck`, `test:run` (1290 tests), `build` and the catalog-staleness check pass; `npm audit` reports 0 vulnerabilities. `format:check` reports `.github/dependabot.yml` exactly as on `main` before this change (pre-existing drift, not touched here). Fresh-subagent review approved. |
| `approver` | orchestrator, under maintainer's standing authorization for dependency updates |
| `date` | 2026-12-14 |
| `risk_tier` | trivial |
