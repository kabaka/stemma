<!-- ai-dlc:link-check-ignore-file -->

# Decision Record — combined Dependabot updates (#101, #102) merge

Trivial-tier dependency unit, recorded by the orchestrator under the maintainer's standing
authorization for Dependabot backlog work. Merging to `main` also triggers the Pages deploy, so
this covers Gate 3 and the coupled Gate 4 publish.

## Machine fields

| Field | Value |
| --- | --- |
| `decision_id` | DR-0042 |
| `transition` | `construction-to-merge` (coupled `to-operations` Pages publish authorized in the same action) |
| `chosen_option` | `approve` |
| `target` | `main` |
| `unit_of_work` | #101: zustand 5.1.0 → 5.1.1. #102 (dev-dependencies group): @vitejs/plugin-react 6.3.1 → 6.4.0, oxlint 1.98.0 → 1.99.0, vite 8.4.4 → 8.4.6. No source changes. |
| `rationale` | Minor/patch bumps. `npm run lint`, `typecheck`, `test:run`, `build` and the catalog-staleness check pass; `npm audit` reports 0 vulnerabilities. `format:check` reports only `.github/dependabot.yml`, exactly as on `main` before this change (pre-existing drift, not touched here). Merge is conditional on a fresh-subagent review raising nothing material. |
| `approver` | orchestrator, under maintainer's standing authorization for dependency updates |
| `date` | 2026-12-28 |
| `risk_tier` | trivial |
