# UX issue register

One row per issue. Severity: **S1** blocks a journey or misleads about data; **S2** causes errors or confusion; **S3** polish. Status: Open, In progress, Fixed (needs QA), Closed, Won't fix (Jimmy's decision).

Every issue says where it came from. Issues found by reading code but not tested by a person are **[Unverified]**.

| ID | Journey | Issue | AC | Sev | Source | Status |
| --- | --- | --- | --- | --- | --- | --- |
| UX-001 | J2 | Insurance cards on Home and the Yaris page are tagged "Official · DVSA", but DVSA holds no insurance data. | AC-05 | S1 | Notion changelog v04 "Still open" (Figma) | Open |
| UX-002 | J2 | "Skip, keep as a document" lacks the UX board's "Add details" nudge and snackbar. | AC-08 | S3 | Notion changelog v04 (Figma) | Open |
| UX-003 | J3 | V1 path (skip extraction → J2 "Add details?") is not prototyped; only Phase 2 is shown. Left by decision. | — | S3 | Notion changelog v04 | Open (by decision) |
| UX-004 | All | Code supports only two provenance states (official/owner); PRD requires four. | AC-05 | S2 | Code review of `src/App.tsx` [Unverified] | Open |
| UX-005 | All | Hard-coded colours outside tokens (`#1f3a93`, `#eef0f2`, `#fafafa`, `#eceeef`, `#c9cdd2`, skeleton greys, top bar rgba). | AC-12 | S3 | Code review of `src/styles.css` [Unverified] | Open |
| UX-006 | J1 | Hero heading is 32px/30px in CSS; Figma Display style is 36/42. Needs a frame-by-frame check. | AC-12 | S3 | Figma variables vs CSS [Unverified] | Open |
| UX-007 | J1 | Vehicle page "Set insurance date" and "Set service date" tiles only show a "coming in the app" toast. | AC-02 | S2 | Code review [Unverified] | Open |
| UX-008 | All | Data is lost on page reload (no persistence). Expected for a prototype; must not be tested as a failure of AC-08 until a backend exists. | AC-08 | S3 | Code review | Open (known limit) |
| UX-009 | All | Duplicate CSS rules for `.main`, `.wordmark` and `.toast`; later rules override earlier ones. | AC-12 | S3 | Code review [Unverified] | Open |
| UX-010 | J2, J5 | Picker wheels, spring-on-drag and reduced motion could not be tested in Figma; must be checked in code. | AC-11, AC-12 | S2 | Notion changelog v03/v05 | Open |
| UX-011 | J4 | Year field should use the number pad in the build. | AC-11 | S3 | Notion changelog v05 | Open |
| UX-012 | J4 | Photo flow uses drawn placeholders; camera/photos permission prompt and cropping not prototyped. | — | S3 | Notion changelog v06 | Open |

## Adding an issue

Use the next ID. Include steps to reproduce or the Figma node, the failed criterion, evidence, and the source. Link the fixing PR in the Status column.
