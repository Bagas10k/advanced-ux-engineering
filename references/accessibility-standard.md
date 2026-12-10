# Accessibility & inclusive interaction

Target WCAG 2.2 AA where applicable; verify actual product/legal requirements. Follow semantic HTML first, WAI-ARIA APG for composite widget behavior, not arbitrary role attributes. APG examples need testing with target assistive tech; they are not certification. Avoid false claims of full compliance.

- Keyboard all functions reachable; logical tab order, no trap except intended modal, Escape/back/cancel appropriate, visible focus not obscured by sticky bar. Restore focus after modal or deletion to logical next element. Arrow keys in composite grid/menu/tabs as pattern specifies; don't capture arrow keys globally or break text input.
- Meaningful names/labels, headings/landmarks, state/value/expanded/selected announcements; native semantics when possible. Use live region for meaningful async updates, not every pointer move. Icon buttons have accessible names. Error identifies field and correction, not color alone.
- Text contrast AA typically 4.5:1 normal, 3:1 large; meaningful non-text controls/focus visual contrast check, including hover/disabled as applicable. Don't rely on color; chart and badges use labels/shapes. Test translucent surfaces on actual backgrounds and theme variants.
- Pointer targets: WCAG 2.2 AA 24x24 CSS px minimum or permitted exception; prefer 44x44 for common touch controls where possible. No hover-only interactions, drag-only operation, or multi-point gesture required when simpler alternative possible. Provide reorder/resize menus and inputs, carousel controls, alternative chart and canvas views.
- Reflow/zoom and text scaling: test 320 CSS px equivalent viewport, 200% text zoom, and horizontal scroll only where two-dimensional content requires it. Long text, localization, browser settings, contrast mode. Preserve content and actions.
- Reduced motion: honor prefers-reduced-motion; avoid flashing and unnecessary parallax, provide pause/stop for moving content where required, no loss of information when animation disabled.
- Table: semantic header associations; role=grid only when implementing composite interaction; virtualization/canvas must expose meaningful alternative and tested focus strategy.

## Verification
Automated axe or existing accessibility tool (if available), manual keyboard-only, touch, visible focus, screen reader smoke test when available, reduced motion, zoom, contrast and error feedback. Automated tools alone are insufficient; record which checks actually ran. See https://www.w3.org/WAI/ARIA/apg/patterns/ and https://www.w3.org/TR/WCAG22/.