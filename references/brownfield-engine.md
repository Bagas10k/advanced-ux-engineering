# Brownfield: safe adaptation of existing UI

## Preflight
Baca repo instructions, git status (read-only), relevant route/component tree, styles/token cascade, lockfile/imports, state owners, API contracts, permissions, flags, shared consumers, current tests. Jangan reset/stash/overwrite unrelated user changes. Untuk screenshot/metrics gunakan synthetic fixture atau data non-sensitive. Baseline: flow, viewport/theme, visible states, a11y, performance bila target, tests known failures. Jika tidak bisa run, tandai unverified dan pilih perubahan reversibel.

## Scope lock
Tulis intended delta + invariant. Color-only = token mapping lokal/approved shared scope, preserve typography/layout/interaction/API. Font-only = typography plus reflow fixes necessary; tidak redesign. Layout-only = geometry/responsive, preserve data/action and style unless necessary. Motion-only = motion contract, preserve state/timing semantics. Engine migration = preserve functional equivalence (sort/filter/export/edit/permissions/persistence); perubahan perilaku baru hanya bila diminta. Jika global token berdampak di luar scope, pilih semantic/component mapping yang tepat atau minta keputusan.

## Migration playbook
- Inventory old/new capability and shared consumers; identify mismatch (row ID, filters, paging, dates, locale, money precision, focus, SSR, saved preferences, API errors).
- Prefer patch/adapt existing. Bila engine baru diperlukan, uji vertical slice dengan data dan tests nyata; isolasi domain mapper dan engine-specific state. Adapter hanya bila contract boundary nyata.
- Migrate in reversible steps; feature flag/parallel path hanya untuk risiko yang membenarkannya, bukan kewajiban. Never dual-write financial data. Version preference schema and migration, validate/sanitize restore; safe reset only UI prefs, never business data.
- Verify old workflow + new workflow, real permissions, keyboard/touch, data totals/rounding/selection/export, async failure, route changes, theme, viewport. Bandingkan baseline dengan fixture/environment sama. Existing failures dilaporkan, bukan dihapus.
- Rollback: record prior compatible component/flag/version and preference migration reversibility. Jangan melakukan rollback destruktif atau deploy tanpa wewenang. Remove old engine only when no consumers and cutover accepted. Avoid two engines owning same DOM/state.

## Before/after evidence
Task success and actions, errors, keyboard steps, visual alignment/contrast, actual latency/bundle/trace when relevant. Jangan memberi skor estetika numerik palsu. Untuk perbaikan lokal cukup bukti lokal dan shared consumer check. Untuk audit, findings saja: severity, reproduction, evidence, impact, recommended level and trade-off.