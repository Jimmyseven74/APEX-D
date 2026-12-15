# Canonical flows

The five core journeys are **[Approved]** in PRD V1.2 §6. Figma holds the canonical screens; this repo implements a subset. When code and Figma disagree, Figma wins unless Jimmy decides otherwise; log the gap in `UX-ISSUE-REGISTER.md`.

## Where each journey lives

| Journey | PRD accept criteria (summary) | Figma page (file `tJ3VknuWW4sJCRY83G66gd`) | In this repo |
| --- | --- | --- | --- |
| J1 · Add a family car | Lookup errors have a fallback; optional details don't block; official vs owner data distinguished; reminders configurable per car. | `15:2`; test copy in section `153:4697` | Yes: `View.kind = "onboarding"`, `Flow` entry → loading → confirm → signup; reminder offer sheet |
| J2 · Manage two family cars | Independent records; correct car on every reminder; updates persist; overview scannable. | `32:125`; test section `153:4907` | Partly: Home "Needs attention / Coming up", My Garage, vehicle page, date update with official vs owner compare |
| J3 · Build enthusiast history | Draft never shown as confirmed; reject/edit; original file kept; failure loses nothing. | `32:126`; test section `153:5052` | Minimal: "Add a document" sheet attaches a file name. No records or extraction |
| J4 · Add a classic or import | No invented specs; unknown fields optional; all core features available. | `32:127`; test section `153:5220` | Partly: `Flow.name = "manual"` after a failed lookup (reg containing "ZZ") |
| J5 · Act on a reminder | Configurable lead time and channel; opt-out; no duplicates; stale data marked; reschedule on change. | `32:128`; test section `153:5530` | Partly: reminder actions sheet (update date, mark done, snooze, turn off) and task screens |

Other Figma pages: ★ Master prototype `32:129` (copies of J1–J5 linked end to end); Flow patterns `11:2`; Journey coverage `1:81`; Test prototype · Round 1 (Dec 2026) `153:4696`. UX flows board (FigJam): `ARBXnQRg0tVBv8Hamrt8rW`.

## Steps per journey [Approved, PRD V1.2 §6]

**J1:** discover value before sign-up → enter UK registration (failure or not UK-registered → J4) → "Is this your car?" → see MOT/tax → sign up (Apple, Google, email) → reminders offered in context, only when a real MOT or tax date exists → land on vehicle page with "Set reminder" tiles for insurance and service. Adding a car already in the Garage opens it.

**J2:** Home shows due items across cars, soonest first → find an upcoming MOT → open the car, review records, upload an invoice or update a date (if owner date differs from official, show both with source; owner chooses; reminders follow the earlier date until resolved) → back to Home with refreshed state.

**J3:** open car → upload invoice → Agent extracts draft (Phase 2) → owner reviews/edits/confirms → timeline shows record and evidence. V1 path: skip extraction, owner adds details (PRD open decision 7).

**J4:** lookup fails/unavailable/not UK-registered → manual setup keeps any reg typed → catalogue search or manual details, labelled Owner-added → MOT/tax dates, exempt (optional yearly check) or skip → add history and documents; a UK reg can be added later.

**J5:** opted-in owner gets a reminder → it names car, due date and source → owner opens car and updates the record → new date reschedules reminders.

## Hand-offs between journeys [Approved, Notion changelog v01/v04]

J1 lookup failed or not UK-registered → J4. J1, J3, J4, J5 → J2 Home ("View on Home"). J4 "Add a service record" → J3. J5 "Mark as done" → J2 invoice upload. J5 "Update date" → J2 date conflict check.

## Navigation rules [Approved, Notion changelog v01/v03]

- Top bar types: Root (tab destinations), Back (drill-down), Close (task flows).
- Tabs: Home, My Garage, Account; each tab opens its root screen. No tab bar before sign-up or inside task flows.
- Drill-down pushes from the right (300ms ease-in-out); task flows slide up (300ms ease-out); tabs and loading fade; dialogs fade and scale 95→100% (200ms).
- Bottom sheets: open 300ms ease-out, close 240ms, sheet-to-sheet morph 300ms ease-in-out. Scrim tap, × or Back dismisses.

## Demo data in this repo

`AB12 CDE` (VW Golf, MOT due soon) and `CD34 EFG` (Toyota Yaris, tax expired). Any plausible reg returns a generated car; a reg containing "ZZ" simulates a failed lookup. Figma example cars: Family Golf AB12 CDE, Town Yaris CD34 EFG, Weekend MX-5 J123 ABC.
