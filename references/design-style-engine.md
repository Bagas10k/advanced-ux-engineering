# Visual style decision and adaptation
Style is a multi-dimensional profile, not a theme label or a requirement to copy a product. A single application can use dense operational table, editorial landing page and subdued settings while preserving brand and tokens.

## Design profile dimensions
Intent/brand, color/contrast, typography roles, spacing rhythm, density, grid/composition, shape, surface/material, elevation/lighting, iconography, imagery, navigation, motion personality, responsive behavior, light/dark/high contrast if supported. Lock unchanged dimensions for scoped work. Decide from task, brand, data density, device and explicit reference; default to existing style, not universal SaaS dashboard. New style needs rationale and representative states.

| Visual language | Useful when | Design recipe and guardrail |
|---|---|---|
| Enterprise/operational | repeated dense tasks | stable alignment, compact but readable rows, tabular nums, restrained color, minimal motion; avoid card-per-field |
| Minimalist | focus and clarity | restrained palette, strong type and spacing hierarchy; do not hide labels/actions |
| Bento/modular | overview of heterogeneous modules | anchor dominant item, group related info, consistent grid rhythm; not for every data table |
| Editorial/Swiss | story, content, portfolio | typographic hierarchy, grid, asymmetry, deliberate negative space; maintain reading order |
| Glass/liquid-glass inspired | layered control surfaces over contextual content | bounded blur/reflection/refraction-like styling, foreground contrast, opaque fallback; not full-page blur |
| Neo-brutalist | bold expressive brand | strong borders, hard shadow, high contrast, sharp hierarchy; not at expense of task clarity |
| Soft/neumorphic | selective decorative surfaces | subtle light/shadow, clear visible control boundary and focus; avoid low-contrast controls |
| Spatial/workspace | canvas and multi-panel tools | meaningful z-layers, dock/toolbar/selection, zoom, bounded overlays; keyboard alternatives |
| Luxury/cinematic | curated brand storytelling | controlled rhythm, imagery, accent restraint, optional reveal; no scroll hijack |
| Playful/retro | expressive consumer context | characterful type, color, purposeful feedback; preserve legibility and familiar interaction |
Style families can mix dimensionally; choose one dominant direction, supporting accents limited by coherence. Do not treat profile as a requirement to add features.

## Adaptation steps
1. Inspect actual existing visual language and token roles; use screenshots if possible.
2. Translate request into delta: color only, density, layout, material, typography, complete style, or reference fidelity. Preserve unaffected dimensions.
3. Map new roles into authoritative token system; derive theme contrast in all relevant states. Theme switch only if requested or already supported; semantic tokens remain stable. Library theming via supported hooks/API, no fragile global overrides.
4. Prototype representative state(s) not entire rewrite; assess alignment, text scale, affordance, balance, content hierarchy and real data. Compare against requirements and baseline.
5. Validate consistent controls and all relevant viewport/themes; do not claim pixel-perfect without comparison.

## Visual sufficiency gate
No arbitrary gradients, excessive nesting, pointless pill shapes, gratuitous glass, default template look where custom needed, or redundant icons. No prohibition on them when useful. Primary task visible, hierarchy intentional, contrast reliable, coherent spacing, stable behavior; stop when style and task fit.