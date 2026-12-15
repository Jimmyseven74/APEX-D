# State model

Two models exist: the **product data model** in PRD V1.2 §8–9 [Approved], and the **prototype state** in `src/App.tsx` [as built]. The prototype keeps everything in React state in memory; a page reload loses all data.

## Provenance states [Approved, PRD §8]

| State | Meaning |
| --- | --- |
| Official | Retrieved from an authorised source (DVLA/DVSA). |
| Document-supported, owner-confirmed | Owner reviewed an evidence-backed record. |
| Owner-added | Entered manually without evidence. |
| Unconfirmed | Imported or AI-extracted draft awaiting review. |

Rules: AI output is never official; owner-confirmed data is never silently overwritten; show source, confirmation state and retrieval/update date. Unverified or stale dates must not be called official (DG-034).

**As built:** `DateInfo.source` is `"official" | "owner"`, but the UI labels official values **"Sample data"** because no real integration exists. Document-supported and Unconfirmed are not implemented.

## Due status [as built, `statusFor`]

| Status | Rule | Label | Icon |
| --- | --- | --- | --- |
| `valid` | more than 30 days away | Up to date | ✓ |
| `due-soon` | 0–30 days away | Due soon | ! |
| `expired` | date has passed | Expired | ✕ |

The 30-day window is a prototype choice [Unverified as a product rule]. Reminder lead time shows "2 weeks before", a placeholder [Approved as placeholder, changelog v01; PRD open decision 1 still open].

## Prototype state (`src/App.tsx`)

- **`Car`**: id, registration, make, model, year, colour, `mot`/`tax` (`DateInfo`), `retrievedAt`, `source` (`lookup` | `owner`), `reminders`, `channel` (`push` | `email`), per-category `off` and `snoozed`, `documents`.
- **`View`** (current screen):
  - `onboarding` with a `Flow` (pre sign-up, no tab bar)
  - `tab` (`home` | `garage` | `account`)
  - `vehicle` (drill-down, remembers origin tab)
  - `add` with a `Flow` (Add a car after sign-up)
  - `task` (`TaskStep`: `update` → `compare` → `done` → `next` → `uptodate`)
- **`Flow`**: `entry` (optional error) → `loading` → `confirm` | `manual` → `signup`. Back steps one step back; from `entry` it leaves the flow.
- **`Sheet`**: `offer` (`offer` | `blocked`), `actions` (`menu` | `snooze`; snooze `tomorrow` | `week` | `pick`), `docs`.
- **`Toast`**: message with optional action (e.g. "View on Home"); 2.5s, or 5s with an action.

Transitions that matter for QA:

- After save, the vehicle page shows; the reminder offer opens 600ms later **only if** an MOT or tax date exists, otherwise a toast confirms.
- Task flows hide the tab bar until `uptodate`.
- Sheets close after `SHEET_CLOSE_MS`, or at once with reduced motion.

## Product data model [Approved, PRD §9; not built]

User, Garage, Vehicle, OwnershipRecord, Document, ImportantDate, ReminderRule, ReminderDelivery, Expense, AgentSuggestion.

## Required states per screen [Proposed]

Every screen that loads or saves data must define: empty, loading, success, partial/unavailable data, error with recovery, and offline (once a backend exists). Record missing states in `UX-ISSUE-REGISTER.md`.
