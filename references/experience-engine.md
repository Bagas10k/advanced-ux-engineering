# Experience, information architecture and product UX
Start from job, not components. Map entry → find/understand → act → confirm → recover. Identify primary task, supporting data and decision, frequent vs rare operations, consequence of error, novice/expert. Use real workflow or clearly labelled assumptions; no invented user research.

## Pattern decisions
| Need | Pattern | Avoid |
|---|---|---|
| Frequent navigation across modules | stable sidebar/topbar, active state, meaningful grouping | hiding main tasks in decorative docks |
| Few local views | tabs/segmented control with proper semantics | tabs as arbitrary nested navigation |
| Deep hierarchy | breadcrumbs + local context | breadcrumbs as only navigation |
| Large searchable dataset | server-backed search/filter, visible applied filters and clear | fetching all rows, ambiguous search scope |
| Rare secondary actions | overflow/context menu with keyboard path | hiding primary action |
| Complex multi-step task | stepper/wizard only when dependency/order matters, save draft if warranted | forcing steps for simple form |
| Compare items | aligned comparison/table and consistent units | random cards with misaligned metrics |
| Discover images/items | grid, filter/sort, detail view | mandatory masonry when scan order matters |
| First-run | clear empty state and contextual guidance | blocking product tour by default |
| Expert repeated workflow | shortcuts, bulk selection, saved views when requested/evidenced | hidden-only shortcuts or automatic complexity |

## Content and feedback
Clear action verbs, domain terminology, local language, units, dates/timezone, currency and number format; format display separately from underlying values. Do not truncate critical labels or use icon-only actions without names. Prefer inline field guidance and error recovery over generic toast. Destructive actions: clarify consequence, confirm proportionate risk, undo when truly reversible, never misleading undo. Preserve entered data on retry when safe. Use progress indicators only for real work. Distinguish zero, missing, unknown and unavailable.

## Usability validation
Walk through top task, wrong input, cancel, back/forward, failed request, insufficient permissions, repeated task, mobile and keyboard. Measure task completion/actions/error count if evidence available; no fabricated conversion or satisfaction claims. Prioritize blockers > frequent friction > cosmetic issues. Progressive disclosure should not obscure required information.