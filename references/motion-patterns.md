# Motion pattern and physics catalog
| Pattern | Appropriate use | Engineering contract |
|---|---|---|
| Fade/state | tooltip, small state change | no layout jump; focus/aria not delayed |
| Slide/expand | panel, accordion | from logical origin; height layout cost measured; correct focus |
| Scale/press | button feedback | stable hit area, small amplitude |
| FLIP | reorder/layout changes | capture first/last bounds, invert delta, play to identity; batch reads/writes, stable keys, nested transform care |
| Shared element | photo detail, spatial continuity | unique stable identity, no duplicate interactive controls; instant fallback |
| Spring | settle after drag, dock, direct manipulation | tune stiffness/damping/mass/velocity; interruptible, avoid uncontrolled overshoot |
| Inertia | swipe/pan | bounds, friction, clamp, velocity caps, stop/cancel and keyboard path |
| Morph | state/shape continuity | compatible geometry, avoid disguising state; fallback |
| Stagger | meaningful small group | tiny offsets, no delayed usability, no hundreds of queued rows |
| Scroll-driven/parallax | optional storytelling | preserve native scroll, anchors, keyboard, no mandatory scroll effects |
| Timeline/orchestration | multi-part meaningful sequence | parallel where independent, cancel on route change, no arbitrary gates |
| Path/illustration | expressive assets or instruction | pause/static alternative, licensed assets |
| Skeleton/data transition | real loading/change | no fake delay, correct final value, no misleading interpolation |

Easing: linear for constant-rate progress; ease-out often useful entering; ease-in sometimes exiting; ease-in-out for spatial transition; choose by context. Spring physical model uses stiffness, damping, mass, initial velocity; overshoot depends on parameters and implementation. Do not call cubic-bezier approximation physical simulation. Match current engine parameter units and reduced-motion APIs. Direct manipulation follows pointer (no lagging tween); spring/inertia only after release if useful. Handle velocity, pointer capture, cancellation, scroll, collision and snap boundaries; preserve current visual state when interrupted.

Timing defaults (only if no existing token; verify against task and device): press 80–150 ms, hover/focus 100–180, tooltip/dropdown 100–220, accordion 180–300, modal 180–300, sidebar 200–350, tabs 150–250, layout 200–350, shared element 250–450, charts 250–600, optional hero 400–800. Frequent tasks shorter or instant; larger transitions may need longer only for comprehension. Spring settles dynamically; don't force fixed duration where library uses physics.