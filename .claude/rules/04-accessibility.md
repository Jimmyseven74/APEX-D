# Accessibility

Target: WCAG 2.2 AA (PRD V1.2 §11). Treat failures as defects, not polish.

1. Text and UI contrast meet AA; use only the AA-tested token pairings.
2. Every control works by keyboard, in a logical order, with a visible focus ring (`--focus`).
3. Sheets and dialogs move focus in, trap it while open and return it on close.
4. Every control has an accessible name; icons are `aria-hidden` when decorative.
5. Errors use `role="alert"` or are linked with `aria-describedby`; status changes are announced (`role="status"`/`aria-live`).
6. Status and provenance are never conveyed by colour alone.
7. Honour `prefers-reduced-motion`.
8. Touch targets at least 44px; forms use correct input types and labels.
9. Run `/accessibility-audit` on changed screens; record results against AC-11.
