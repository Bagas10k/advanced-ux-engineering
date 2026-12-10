# Motion decision engine
Motion is optional unless needed to express feedback/continuity or explicitly requested. A beautiful interface can be static. No automatic page entrance animation, bounce, parallax, or looping effects. Use existing motion language first.

## Select motion from purpose
| Purpose | Preferred approach | When to reduce/skip |
|---|---|---|
| Immediate state feedback | instant/color/short opacity or press scale | frequent data entry, focus must remain stable |
| Show origin/destination | slide/expand/shared element | large movement, unsupported platform, no meaningful spatial relation |
| Reorder/resize/layout | direct pointer tracking, FLIP or layout transition on settle | many items/virtual rows, reduced motion |
| Enter/exit transient overlay | short fade or directional transition | blocking critical action, rapid successive overlays |
| Visualize real data change | highlight or bounded interpolation, final value accessible | high-frequency updates, accounting values must be exact |
| Explain/guide | deliberate sequence with controls | users already familiar, frequent task |
| Brand expression | restrained reveal, stagger, morph or scroll choreography | operational workflow, low-power devices, motion-sensitive users |

## Personality (defaults only)
Enterprise/operational: minimal, quick, no unnecessary bounce. Minimalist: subtle, smooth. Liquid-glass inspired/spatial: bounded spring, continuity and morph only when beneficial. Bento: layout transition if rearrangement meaningful. Playful: controlled overshoot on low-risk feedback. Editorial/luxury/cinematic: selective reveal and rhythm, never scroll hijack. Existing motion tokens win. Frequency and user accessibility override style. Do not equate aesthetic style with animation intensity.

## Decision sequence
Purpose → trigger/frequency → from/to and stable identity → property/technique → motion profile + token → interruption/cancel/reverse → fallback/reduced motion → performance proof. Choose none/minimal/functional/expressive per interaction; no global mandate. Use native CSS/WAAPI for simple interactions; View Transitions only if supported with fallback; AutoAnimate/FLIP for relayout; Motion/React Spring for genuine physics/gesture; GSAP for timeline/scroll choreography; Rive/Lottie for required animated assets; full physics/3D engine only if actual simulation/3D requirement. Check existing engine, version/adapter/license and bundle before adding; avoid duplicate motion engines.

## Required protections
Animation must not delay data commit, hide critical status or move click target away; handle rapid clicks, cancel, route change, resize, re-render, and reduced motion. Use transform/opacity where practical; profile layout, blur, shadow, repaint and compositing. No blanket will-change. Pause/cleanup when offscreen/unmounted if relevant. No recurring decorative motion in working views by default. See motion-patterns and motion-system for advanced implementation.