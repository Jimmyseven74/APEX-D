# Design system

Source of truth: Figma **APEX DREAMS — Design System v01** (file key `tJ3VknuWW4sJCRY83G66gd`). Code implementation: `src/styles.css`, `src/Sheet.tsx`, `src/icons.tsx`.

## Foundations [Approved, Notion changelog v01/v03]

- Brand colours exactly as in Brand & Product Guidelines V0.1; every UI text pairing uses semantic tokens tested to WCAG 2.2 AA.
- Heritage Green is the only accent in product UI. Paddock Tan is editorial only. Racing Blue is for focus and info only. Tarmac Grey is decorative only (fails text contrast).
- Light theme only; dark theme is an open decision.
- Inter is a provisional typeface; no logo ("APEX DREAMS" set in plain type).
- 4px spacing base; radii 8, 12, 20 (provisional); minimum touch target 44px.
- Status always uses icon + word, never colour alone. Provenance uses four tags: Official, Document-supported, Owner-added, Unconfirmed.
- Motion: two curves only. Ease-out `cubic-bezier(0.23, 1, 0.32, 1)` for entering/leaving; ease-in-out `cubic-bezier(0.645, 0.045, 0.355, 1)` for on-screen movement. Max 300ms; exits ~20% faster. Chip/Toggle/RadioOption 150ms. Reduced motion must be honoured in code.

## Tokens in code [as built, `src/styles.css`]

Comments in `styles.css` map each CSS variable to its Figma variable.

| CSS variable | Figma variable | Value |
| --- | --- | --- |
| `--ink` | color/text/primary | #191919 |
| `--muted` | color/text/secondary | #55504a |
| `--green` | color/text/accent, color/accent/default | #626452 |
| `--accent-soft` | color/accent/soft | #ebebe4 |
| `--action` / `--action-hover` | color/action/primary(-hover) | #191919 / #333333 |
| `--focus` | color/border/focus | #172c48 |
| `--line` / `--line-strong` | color/border/subtle / strong | #d8d4ce / #7a7369 |
| `--surface` / `--sunken` / `--bg` | color/surface/card / sunken / page | #ffffff / #f4f2ee / #eae7e2 |
| `--plate` | color/plate | #f5cc1c |
| `--ok-*` / `--warn-*` / `--bad-*` | color/feedback/success / warning / error | see file |
| `--r-sm` / `--r-md` / `--r-lg` | radius/sm / md / lg | 8 / 12 / 20px |
| `--ease-out` / `--ease-in-out` | motion tokens (v03) | as above |

**Verified against Figma (15 Dec 2026, node `153:4698`):** text-primary #191919, text-secondary #55504a, text-on-dark #ffffff, action-primary #191919, surface-page #eae7e2, space-2 = 8, space-4 = 16, target-min = 44, radius-sm = 8; text styles **Display** Inter Bold 36/42, −0.5 tracking and **Body** Inter Regular 16/24. Other values have not been re-checked against Figma in this setup [Unverified].

**Known gaps [Unverified, see issue register]:** Figma's code syntax names (`--text-primary`, `--surface-page`, `--space-*`, `--target-min`) differ from the CSS names; spacing and type tokens are not CSS variables yet; several colours are hard-coded (`#1f3a93`, `#eef0f2`, `#fafafa`, `#eceeef`, `#c9cdd2`, skeleton greys, top bar `rgba(246,246,244,0.92)`); `README.md` still says the colour tokens are placeholders.

## Components

Figma pages: Foundations, Icons, Actions & Inputs, Status & Data, Garage, Feedback & Overlays, Navigation, Flow patterns. Code equivalents (CSS classes and React components):

| Figma | Code |
| --- | --- |
| Button (primary/secondary) | `.btn-primary`, `.btn-secondary`, `.btn-small` |
| Top bar (Root/Back/Close) | `TopBar` |
| Tab bar | `TabBar` |
| Bottom sheet, sheet header, sheet row | `BottomSheet`, `SheetHeader`, `SheetRow` (`src/Sheet.tsx`) |
| Toast | `.toast` |
| Chip, RadioOption | `.chip`, `.choice` |
| Status pill / attention row | `.pill-*`, `StatusRow` |
| Registration plate field | `.plate` |

Figma-only, reference only: Keyboard, DatePicker, TextField type Search.

## Figma ↔ code alignment

**Integration status (verified 15 Dec 2026):**

- Figma MCP connector: **available** in Claude sessions for Jimmy's account (full seat, pro team). It can read metadata, variables, screenshots and design context.
- Code Connect: **not set up**. `get_code_connect_map` returns no mappings for the test prototype page, and the repo has no `*.figma.tsx` files or `@figma/code-connect` dependency.
- Token sync (Tokens Studio, Style Dictionary, variables export): **none** in this repo. Tokens are copied by hand.

**Alignment rules [Proposed]:**

1. Figma changes first, then code. Code never introduces a token, component, variant or interaction pattern that is not in Figma.
2. Token names: record the Figma variable name next to each CSS variable (as now). Adopting Figma's code-syntax names is a decision for Jimmy.
3. Components: one code component per Figma component; variants map to props or modifier classes with the same names.
4. Interaction patterns: follow `CANONICAL-FLOWS.md` navigation rules and the motion tokens.
5. Each Figma-to-code PR lists the Figma node IDs used and the result of a visual comparison.
6. Drift found in either direction goes into `UX-ISSUE-REGISTER.md`; decide which side changes before fixing.
7. Optional later: set up Code Connect (`/figma-code-connect`) so Figma shows the code component. Needs Jimmy's approval.
