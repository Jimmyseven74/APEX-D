---
name: ux-flow-audit
description: Audit a Digital Garage journey (J1–J5) in code or Figma against the 12 UX acceptance criteria and record issues. Use before and after any UX change, or when asked to audit or review a flow.
---

# UX flow audit

## Purpose
Give an evidence-based Pass/Fail/Unverified/N/A verdict for each of the 12 acceptance criteria on one journey, and log every problem.

## When to use
Before redesigning a journey (baseline), after implementing a change, before release, or when Jimmy asks for a flow review.

## Required inputs
- Journey ID (J1–J5) or flow name.
- Target: build/commit or URL, and/or Figma node IDs.

## Relevant documentation
`docs/UX-ACCEPTANCE-CRITERIA.md`, `docs/CANONICAL-FLOWS.md`, `docs/STATE-MODEL.md`, `docs/UX-ISSUE-REGISTER.md`, rule `01-ux-flow-integrity`.

## Execution process
1. Read the journey's steps, hand-offs and PRD accept criteria in `CANONICAL-FLOWS.md`.
2. Map every screen and state in the target (code: `View`/`Flow`/`Sheet`/`TaskStep`; Figma: `get_metadata` on the journey page).
3. Walk the happy path, every branch and every error path (e.g. reg containing "ZZ", missing dates, notifications blocked).
4. For each interactive element, confirm its destination; list dead taps and dead ends.
5. Assess AC-01 to AC-12 with evidence (screenshot, node ID, file:line).
6. Log each Fail as a new row in `UX-ISSUE-REGISTER.md` with severity and source.

## Quality gates
- All 12 criteria have a result; none left blank.
- Every Pass has evidence; every Unverified says why it could not be checked.
- No issue is reported without a reproducible step or node reference.

## Expected deliverables
Completed assessment table (template in `UX-ACCEPTANCE-CRITERIA.md`), screen/state map, new issue-register rows.

## Definition of done
Assessment saved in the PR or an audit report, issues logged, and the journey's overall status stated: Complete only if no applicable criterion is Fail or Unverified.
