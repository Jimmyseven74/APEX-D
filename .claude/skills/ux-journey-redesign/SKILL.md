---
name: ux-journey-redesign
description: Propose a redesign of a Digital Garage journey from audit findings, with options and trade-offs, for Jimmy's approval before any build. Use when asked to redesign or improve a flow.
---

# UX journey redesign

## Purpose
Turn audit findings and requirements into a clear, approvable proposal for a journey, without changing product scope on our own.

## When to use
After a `ux-flow-audit`, when Jimmy asks to rework a journey, or when usability findings show a journey failing.

## Required inputs
- Journey ID and the problem to solve (issue IDs, research findings or Jimmy's request).
- The redesign brief, if supplied (`docs/UX-REDESIGN-BRIEF.md`).

## Relevant documentation
`docs/UX-REDESIGN-BRIEF.md`, `docs/CANONICAL-FLOWS.md`, `docs/UX-ACCEPTANCE-CRITERIA.md`, `docs/DESIGN-SYSTEM.md`, `docs/UX-ISSUE-REGISTER.md`, PRD V1.2 in Notion.

## Execution process
1. Restate the problem with its sources. Separate approved requirements from assumptions.
2. Run or reuse a baseline `ux-flow-audit`.
3. Benchmark the pattern (e.g. the `mobbin-flow-benchmark` skill if available), prioritising well-known apps.
4. Draft 1–3 options using existing design-system components and patterns; note any new component needed.
5. For each option: steps, screens, states, hand-offs, affected criteria, risks, effort.
6. Recommend one option and list decisions Jimmy must make.
7. Stop for approval. Only after approval: update Figma (journey page first, then master) and `CANONICAL-FLOWS.md`.

## Quality gates
- No new requirement, scope or token is introduced without being flagged as Proposed.
- Every option is checked against all 12 criteria on paper.
- Navigation and motion rules are kept.

## Expected deliverables
Redesign proposal (problem, options, recommendation, decisions needed), flow diagram or Figma frames, updated issue links.

## Definition of done
Jimmy has approved an option, and the approved flow is recorded in `CANONICAL-FLOWS.md` and `CHANGELOG.md`.
