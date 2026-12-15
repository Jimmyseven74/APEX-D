# UX flow acceptance criteria

Status of this document: **[Proposed]**. Jimmy asked for "12 UX flow acceptance criteria" as mandatory quality gates, but the master UX redesign brief that defines them was not found in the repo, Notion or project files (checked 15 Dec 2026). The 12 criteria below are drafted only from approved sources (PRD V1.2 and recorded design-system decisions) and each one cites its source. Replace or approve them before the redesign starts.

## How the gate works [Proposed]

Every journey change is assessed against every criterion. Each criterion gets one result:

| Result | Meaning |
| --- | --- |
| Pass | Checked, with evidence (screenshot, test step, code reference). |
| Fail | Checked and not met. Log it in `UX-ISSUE-REGISTER.md`. |
| Unverified | Not yet checked, or cannot be checked in this environment. |
| N/A | Does not apply to this journey. Give the reason. |

A journey **cannot be marked complete** while any applicable criterion is Fail or Unverified. Only Jimmy can accept a known Fail as a waiver, and the waiver is logged in `CHANGELOG.md`.

## The 12 criteria [Proposed]

| # | Criterion | Pass when | Source |
| --- | --- | --- | --- |
| AC-01 | Clear entry and orientation | Each screen has a title; top bar type matches the screen (Root for tabs, Back for drill-down, Close for task flows); the first screen states the value before sign-up. | PRD J1.1; Figma v01 navigation rules |
| AC-02 | No dead ends or dead taps | Every interactive element leads somewhere or is intentionally inert and visibly so; every screen is reachable and has a way out. | Figma v01–v06 prototype audits; Test prototype R9 "No dead taps" |
| AC-03 | Predictable back, close and dismiss | Back and Close return to where the user came from; scrim tap or × dismisses sheets without losing data. | Figma v01 navigation rules |
| AC-04 | Correct vehicle context | Every action, reminder, toast and record names the right car (registration or nickname). | DG-029, DG-033, J2 accept |
| AC-05 | Data provenance is visible | Every significant fact shows its source state; official and owner-entered values are distinguished; stale or sample data is never called official. | DG-009, DG-011, DG-034, PRD §8 |
| AC-06 | Errors have a recovery path | Lookup failure, unavailable data and invalid input each show a clear message and a fallback (e.g. manual entry); nothing the user entered is lost. | J1 accept, J4, DG-001, DG-002, NFR §11 |
| AC-07 | Progressive, non-blocking setup | Optional fields never block saving; useful information appears before a complete profile; progress is a count, not a score. | DG-027, DG-030, J1, DG-021 |
| AC-08 | Feedback and persistence | Every save, update or delete gives visible confirmation, and the new state is reflected wherever it appears (e.g. Home refreshes). | J2 accept, DG-004 |
| AC-09 | Reminders respect consent and dates | Reminders are offered only with a real due date; opt-in, opt-out and channel are clear; changing a date reschedules; no task is marked done without the owner confirming. | J1.6, J5 accept, DG-019, DG-031, DG-032 |
| AC-10 | Plain language | Copy needs no specialist automotive knowledge; labels and buttons say what happens next. | DG-026 |
| AC-11 | Accessible to WCAG 2.2 AA | Contrast, 44px targets, keyboard and screen-reader support, focus visible and managed, status not by colour alone, reduced motion honoured. | PRD NFR §11; Design system v01 |
| AC-12 | Design-system conformance | Only Figma-mapped tokens and existing components are used; motion uses the two easing curves and ≤300ms durations; layout matches the Figma frame. | Design system v01, v03 motion tokens |

## Assessment template

Copy this into the PR description or audit report.

```
Journey: J_ · <name>      Build/commit: <sha>      Date: <date>      Assessor: <agent/person>
| AC | Result | Evidence / note |
| AC-01 | | |
... AC-12
Overall: Complete / Blocked (list blocking criteria)
```
