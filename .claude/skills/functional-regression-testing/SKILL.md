---
name: functional-regression-testing
description: Run the Digital Garage build, type check and manual regression checklist for affected journeys and report results. Use before opening or merging any PR that changes app behaviour or UI.
---

# Functional regression testing

## Purpose
Prove a change works and has not broken existing journeys.

## When to use
Before every PR that touches `src/`, and before release.

## Required inputs
- The change (branch or diff) and the journeys it affects.

## Relevant documentation
`docs/QA-REGRESSION.md`, `docs/CANONICAL-FLOWS.md`, `docs/STATE-MODEL.md`, rule `06-engineering-quality`.

## Execution process
1. `npm install`, `npm run build`, `npx tsc --noEmit`.
2. Identify affected journeys from the diff (which `View`, `Flow`, `Sheet` or `TaskStep` branches changed).
3. Run the regression checklist sections for those journeys plus "Global", using the demo regs (`AB12 CDE`, `CD34 EFG`, a reg containing `ZZ`).
4. Check the browser console for errors.
5. For each failure, capture steps, expected vs actual, and screenshot.
6. If a checklist line no longer matches intended behaviour, flag it; update `QA-REGRESSION.md` only once the behaviour change is approved.

## Quality gates
- Build and type check pass.
- Every affected checklist line has a result.
- No new console errors.

## Expected deliverables
Test report (commands run, outputs, checklist results, failures with repro steps) pasted into the PR.

## Definition of done
All affected lines pass, or failures are logged and the PR is marked blocked.
