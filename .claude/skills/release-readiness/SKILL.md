---
name: release-readiness
description: Assess whether a Digital Garage build is ready to release by consolidating test, QA, accessibility and acceptance-criteria results into a go/no-go recommendation. Use before any production deploy or prototype release to testers.
---

# Release readiness assessment

## Purpose
Give Jimmy a single, evidence-based go/no-go recommendation. Claude recommends; Jimmy decides.

## When to use
Before merging to `main` for a release (Vercel deploys `main`), before a usability round, or before any production launch.

## Required inputs
- Release candidate (branch/commit, preview URL), scope of changes, journeys affected.

## Relevant documentation
`docs/QA-REGRESSION.md`, `docs/UX-ACCEPTANCE-CRITERIA.md`, `docs/UX-ISSUE-REGISTER.md`, `docs/CHANGELOG.md`, PRD V1.2 §15 launch checklist.

## Execution process
1. List what changed since the last release (git log, changelog).
2. Collect results: `functional-regression-testing`, `accessibility-audit`, `typography-layout-qa`, `design-system-compliance`.
3. Collect the 12-criteria assessment for every affected journey.
4. List open S1/S2 issues from the register.
5. For production releases, walk PRD §15 and mark each item.
6. Check docs and changelog are updated.
7. Recommend Go, Go with waivers (list them), or No-go.

## Quality gates
- No Go while any applicable criterion is Fail or Unverified, unless Jimmy waives it in writing.
- No Go with open S1 issues.
- Evidence linked for every result.

## Expected deliverables
Readiness report: scope, results table, blockers, waivers needed, recommendation.

## Definition of done
Report delivered and Jimmy's decision recorded in `CHANGELOG.md`.
