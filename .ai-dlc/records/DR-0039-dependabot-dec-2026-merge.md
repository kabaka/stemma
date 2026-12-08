<!-- ai-dlc:link-check-ignore-file -->

# Decision Record — Combined Dependabot updates (#93, #94, #95) merge

Trivial-tier dependency unit, recorded by the orchestrator under the maintainer's standing
authorization for Dependabot backlog work. Merging to `main` also triggers the Pages deploy, so
this covers Gate 3 and the coupled Gate 4 publish.

## Machine fields

| Field | Value |
| --- | --- |
| `decision_id` | DR-0039 |
| `transition` | `construction-to-merge` (coupled `to-operations` Pages publish authorized in the same action) |
| `chosen_option` | `approve` |
| `target` | `main` |
| `unit_of_work` | Combine #93 (actions/setup-node 7.1.0 → 7.2.0), #94 (react/react-dom 19.3.1, zustand 5.1.0, @types/react 19.3.3, @types/react-dom 19.3.0) and #95 (dev-dependencies group: jsdom 31, @testing-library/jest-dom 8, @rolldown/plugin-babel 0.3, oxlint 1.96, prettier 3.10, vite 8.4, vitest + @vitest/coverage-v8 5.1.2, minor/patch bumps). `vitest` moved to 5.1.2 alongside `@vitest/coverage-v8` (#95 bumped only the latter). |
| `rationale` | oxlint 1.96 adds `react/purity` to the `correctness` category; it flagged two `new Date()` reads during render. Both moved into `useState` lazy initializers (read once at mount) — behavior-preserving, no suppression added. `npm run lint`, `typecheck`, `test:run` (1290 tests), `test:coverage` (unchanged totals), `build` and the catalog-staleness check pass. `format:check` reports `.github/dependabot.yml` exactly as on `main` before this change (pre-existing drift, not touched here). Fresh-subagent review run before merge. |
| `approver` | orchestrator, under maintainer's standing authorization for dependency updates |
| `date` | 2026-12-08 |
| `risk_tier` | trivial |
