<!-- ai-dlc:link-check-ignore-file -->

# Decision Record — combined Dependabot updates (#98, #99) merge

Trivial-tier dependency unit, recorded by the orchestrator under the maintainer's standing
authorization for Dependabot backlog work. Merging to `main` also triggers the Pages deploy, so
this covers Gate 3 and the coupled Gate 4 publish.

## Machine fields

| Field | Value |
| --- | --- |
| `decision_id` | DR-0041 |
| `transition` | `construction-to-merge` (coupled `to-operations` Pages publish authorized in the same action) |
| `chosen_option` | `approve` |
| `target` | `main` |
| `unit_of_work` | #98: actions/upload-pages-artifact 5.0.0 → 5.0.1 (SHA-pinned). #99 (dev-dependencies group): @types/react 19.3.3 → 19.3.4, jsdom 31.2.0 → 31.3.0, oxlint 1.97.0 → 1.98.0, oxlint-tsgolint 7.0.2009 → 7.1.2000, prettier 3.10.2 → 3.10.3, typescript 7.0.2 → 7.1.2, vite 8.4.2 → 8.4.4. Plus a lockfile-only refresh of transitive semver 7.8.5 → 7.8.6 (GHSA-rfgr-cjwv-66j6, reported by `npm audit` on `main`). No source changes. |
| `rationale` | Minor/patch dev-only and CI-action bumps. `npm run lint`, `typecheck`, `test:run` (1290 tests), `build` and the catalog-staleness check pass; `npm audit` reports 0 vulnerabilities (1 moderate on `main` before). `format:check` reports only `.github/dependabot.yml`, exactly as on `main` before this change (pre-existing drift, not touched here). Fresh-subagent review approved. |
| `approver` | orchestrator, under maintainer's standing authorization for dependency updates |
| `date` | 2026-12-21 |
| `risk_tier` | trivial |
