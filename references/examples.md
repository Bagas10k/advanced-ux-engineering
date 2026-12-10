# Worked examples (illustrative, not benchmarks)

## ERP journal read-only
Stack Laravel + MySQL; frontend unknown until audit. Must-have server filter, period/cutoff, precise amounts, export and selection if requested. Native table is viable for simple read-only; if column pinning/visibility/grouping become required, evaluate existing table engine or TanStack adapter matching stack. Backend supplies scoped rows/total; no float-derived ledger. Test cutoff and permissions. Do not add React solely for table. If 100k records, server query and page first; only virtualize if page/workload justifies.

## Custom dashboard
Static bento is CSS Grid; if user can move/resize persistent widgets, evaluate Gridstack or React Grid Layout when React already present. Widget registry and layout schema, edit mode, keyboard move/resize, save/cancel, per-user preferences and mobile ordered stack. Server rejects invalid IDs/unauthorized widget. Profile 10–20 widgets against actual usage; numbers here are illustrative workload, not recommended limit.

## Photo collection with moving layout
Masonry or justified row pattern depending crop/read order. Reserve image dimensions; choose native if it covers target browsers, otherwise photo layout engine. Add lightbox only if fullscreen zoom required. AutoAnimate/Motion/FLIP if filter/reorder transition needed; engine owns layout, animation wrapper owns transform. Respect reduced motion; preserve focus and alt. Test mixed aspect ratio and loading failures.

## Workflow builder
Mermaid for read-only sequence; interactive graph editor only for actual create/connect/edit tasks. Select React Flow/Vue Flow by stack. Graph schema independent of renderer; server validates allowed edges, config and cycles per domain. Draft and publish separate; no workflow execution from drawing alone. Keyboard inspector and connect controls, fit-to-view and undo. Test invalid edges and graph load.

## No dependency example
User asks for card hover, simple tab transition, responsive grid and tooltip. Reuse existing accessible tooltip, CSS Grid and native CSS transitions; no animation library, drag engine, or gallery framework. Document only if significant. Advanced engineering also means knowing when not to use an advanced engine.

## V2 examples — adaptation and deliberate restraint
- Existing UI, request warmer accent only: brownfield L1. Inventory semantic color mapping and all shared consumers, scope to requested module/theme, contrast/focus check. Do not change spacing, font, layout, animation or dependencies.
- Existing ERP journal slow: optimization. Measure network vs rendering vs query first. If backend pagination is bottleneck, report and propose authorized backend change; virtualization alone cannot fix slow SQL. Preserve totals and filters. If existing page size is small, avoid virtualizer.
- Landing page wants expressive brand motion: greenfield or brownfield + enhancement; use timeline only when needed, native scroll, reduced-motion and visible content without animation. Do not apply hero motion to data entry pages.
- Reference screenshot liquid glass: identify geometry and surface roles; bounded translucent toolbar, solid readable data area, fallback. Do not claim exact iOS material physics or infer motion from still.
- Custom dashboard: add resize/reorder only if user needs customization, persist scoped versioned preferences; provide reset, keyboard move, responsive reflow. If layout fixed by task, CSS Grid instead of widget engine.
- Existing forms confusing: experience/state modules, task ordering, clear error and focus, preserve form schema and API. A new library may be unnecessary.