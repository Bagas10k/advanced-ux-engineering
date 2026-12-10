# Quality gates and handoff

## Gates (PASS / FAIL / NOT RUN / NOT APPLICABLE)
| Gate | Evidence required |
|---|---|
| G1 Contract & scope | Actual requested flows and acceptance criteria match implementation; no dummy success, no feature drift |
| G2 Functional | Real events, data states, API boundaries, loading/empty/error/permission, retry/cancel, rapid interactions |
| G3 Visual | Token compliance, hierarchy, alignment, responsive screenshots or manual evidence, dark/light where supported |
| G4 Accessibility | Keyboard, focus, semantics, contrast, touch, reduced motion; screen reader result or NOT RUN |
| G5 Data/security | Server authorization/validation preserved, stable IDs, stale requests, sanitization, safe export/persistence |
| G6 Performance | Relevant baseline/after or NOT RUN; bundle delta, realistic data, no known leaks |
| G7 Build/tests | Repo lint/typecheck/unit/integration/E2E/build as relevant, exact commands/status |
| G8 Dependency & handoff | Compatibility/license evidence, lockfile, reason for new dependency, docs, known risks |

Critical failures (broken main workflow, wrong financial result, permission bypass, data corruption, no accessible essential action, failing required build) block done. Noncritical deviations document and prioritize. NOT RUN does not equal PASS. Status only as supported: `verified`, `implemented — unverified`, `partial`, `blocked`. Don't fake screenshots, benchmark, browser interactions or tests. Don't claim WCAG compliance from axe only.

## Test matrix
Use project's test tooling (Playwright/Cypress/Vitest/etc if already present). Test real flows at narrow/mobile, tablet and desktop widths chosen from repo and actual users, mouse/keyboard/touch if supported, light/dark if supported, typical/max datasets, failed and stale API responses, reload/persistence. For drag: cancel, invalid drop, scroll and keyboard. For animation: interruption/reduced motion. For table: sort/filter/selection/edit/total/export. For canvas: world coordinates/undo/save/invalid imports. Use fixture data in tests only, no sensitive real records in screenshots or logs. Visual snapshots on stable fonts, viewport, dataset and motion state; review intentional changes rather than blindly updating snapshots.

## Handoff lifecycle
At build/refactor: update decision and contract only if they changed. Before deployment: verify production build, no dev-only fixtures/inspection dashboard in public bundle, route/feature flags, license, rollback plan where relevant. For new agent: read repo instructions, contract/decision record, current manifest/lockfile and touched module before acting; compare docs with implementation, mark stale notes and reconcile. Never assume handoff replaces inspecting relevant code. For small tasks, concise final summary suffices; no documentation bloat.

## V2 adaptive gate (G0, G9)
G0 — appropriateness: primary job and scope identified, mode/level appropriate, alternatives considered proportionately; every new dependency, feature or animation has a reason; unaffected dimensions locked. G9 — regression/adaptation: compare intended delta and invariants against baseline; no unrelated changes, old permissions, totals and saved preferences preserved or intentional migration documented. For greenfield use G9 N/A if no existing contract, but still test integrations. G0/G9 mandatory as applicable, not permission to expand scope. Audit-only reports observed evidence, not implementation verification. Do not require excessive documents for low-risk tasks.

## Evidence hierarchy and stop condition
Observed test/trace/screenshot > code inspection > assumption. Label what was actually measured and environment. For design comparisons use concrete findings rather than invented visual score. Check actual user-task success, no unnecessary steps or controls, consistency and acceptance. Stop once must-have meets gate; defer unrelated improvements. A known critical regression blocks verified even if visual improved. No automatic pass for unexecuted tests. If a required acceptance cannot be tested, state unverified and next check.