# Visual engineering — advanced design, not generic template

## Choose visual language from job and brand
Operational ERP: dense but calm, high scanability, clear action/selection, stable layout. Creative/gallery: expressive composition, imagery, bento, masonry, cinematic motion where appropriate. Workspace/editor: canvas-first, layered toolbars, inspector and dockable panels. Consumer/mobile: thumb-friendly, progressive disclosure, transitions with continuity. Do not impose one visual style on every product.

Decompose reference into layout rhythm, hierarchy, typography, surface/material, lighting/depth, iconography, motion and interaction. Translate into existing tokens, not copy raw pixels or invent a second theme. If no token system exists, follow repo conventions; establish minimal semantic tokens only when needed. Define spacing, typography scale, text roles, border, radii, elevation, focus, states, motion and layer roles. Primitive values live in token source, semantic/component token usage in components. Library theming maps to existing tokens via supported API/CSS variables, not global overrides or !important cascades. Dynamic layout positions and data series values remain runtime data.

## Pattern vocabulary
- Editorial/bento: asymmetry with anchor focal point, not random size; preserve reading order.
- Dense operational: compact hierarchy, aligned numbers, restrained separators, sticky task controls; avoid decorative cards inside cards.
- Layered/glass: translucent surface only if contrast remains reliable against variable background; blur bounded and measured; opaque fallback, avoid applying heavy backdrop blur to all rows/cards.
- Spatial workspace: clear foreground/background, selection outlines, snap guides, context actions, zoom/scale; reserve room for keyboard and touch.
- Micro-interaction: action feedback, continuity, state transitions; no decorative motion in critical workflow. Use motion module.

## Composition workflow
Define primary task and visual focal point, select density based on content, choose layout family, create rhythm/spacing, apply typography and color roles, then add only purposeful elevation/material, then motion. Design states (loading, empty, error, permission, disabled, offline if relevant). Responsive isn't shrinking: reflow task priorities, use container width where supported, maintain touch targets and keyboard. Test dark/light if product supports, long localized labels, zoom, wide/narrow screens, actual data including worst-case.

## Visual gate
One clear primary action per context (unless complex editor warrants toolbar), no arbitrary colors or gradients, readable hierarchy, consistent alignment, no clipped labels or meaningless icon-only controls, focus visible, motion intentional, meaningful whitespace. Compare screenshots to existing product/reference and task, not subjective novelty alone. Fix differences intentionally; report exceptions (e.g. brand contrast issue). Do not claim pixel-perfect without measurable reference match.