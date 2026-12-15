---
paths:
  - "src/**/*.css"
  - "src/**/*.tsx"
  - "index.html"
---

# Typography and layout QA

1. Use the Figma text styles (e.g. Display Inter Bold 36/42 −0.5, Body Inter Regular 16/24). Check sizes, weights, line heights and tracking against the Figma frame, not memory.
2. Spacing follows the 4px base. Radii are 8, 12 or 20.
3. Check every changed screen at 375px wide (Figma frame width), at 320px and at the 480px app max width.
4. No text clipping, overlap, unintended wrapping or truncation of key information (registration, dates, status). Test long make/model names and 200% zoom.
5. Fixed elements (top bar, tab bar, toasts, sheets) must not cover content or primary actions; respect safe-area insets.
6. Touch targets are at least 44×44px.
7. Record the comparison (Figma node ID + screenshot) in the PR. Mismatches go in `docs/UX-ISSUE-REGISTER.md`.
