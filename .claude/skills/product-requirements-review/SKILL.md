---
name: product-requirements-review
description: Review a requirement, feature request or brief against PRD V1.2 for scope, conflicts, gaps and testable acceptance criteria. Use before starting new work or when a brief or PRD changes.
---

# Product requirements review

## Purpose
Make sure work starts from a clear, approved, testable requirement and that conflicts are surfaced to Jimmy rather than resolved silently.

## When to use
Before any substantial work; when the redesign brief arrives; when the PRD changes.

## Required inputs
- The requirement or document to review.

## Relevant documentation
PRD V1.2 and PRD Change Log in Notion, `docs/UX-REDESIGN-BRIEF.md`, `docs/CANONICAL-FLOWS.md`, `docs/UX-ACCEPTANCE-CRITERIA.md`, `CLAUDE.md`.

## Execution process
1. Fetch the current PRD (Notion) and note its version and last-edited date.
2. Map the requirement to PRD IDs (DG-xxx), journeys and priority (P0/P1/P2); flag anything outside V1 goals or in non-goals.
3. Check for conflicts with the PRD, changelog decisions, design system and existing docs.
4. Check each requirement is testable; draft acceptance criteria where missing (label Proposed).
5. List assumptions, open questions and dependencies (e.g. PRD §16 open decisions).
6. Classify each item Approved / Proposed / Unverified.

## Quality gates
- Every item traced to a source or marked as new.
- Every conflict listed with options, not resolved.

## Expected deliverables
Requirements review: traceability table, conflicts, gaps, proposed criteria, decisions for Jimmy.

## Definition of done
Jimmy has the decision list; approved outcomes are recorded in the relevant doc and `CHANGELOG.md`.
