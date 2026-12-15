---
name: accessibility-audit
description: Audit Digital Garage screens or Figma frames against WCAG 2.2 AA (contrast, keyboard, focus, screen reader, motion, targets). Use after UI changes and before release.
---

# Accessibility audit

## Purpose
Find and record accessibility barriers against the PRD's WCAG 2.2 AA target.

## When to use
After any UI change; for each journey before release; when reviewing new Figma components.

## Required inputs
- Screens/journeys and build URL, or Figma node IDs.

## Relevant documentation
Rule `04-accessibility`, `docs/DESIGN-SYSTEM.md`, `docs/UX-ACCEPTANCE-CRITERIA.md` (AC-11).

## Execution process
1. Automated pass: run axe (e.g. `npx @axe-core/cli <url>` or Playwright + axe) if available; note that tooling is not installed in the repo.
2. Keyboard: tab through each screen; check order, visible focus, no traps except open sheets, Escape/Back closes sheets, focus returns.
3. Screen reader (VoiceOver): names, roles, states for controls; alerts for errors; status announcements for toasts.
4. Contrast: check text and non-text contrast for every token pairing used.
5. Colour independence: status and provenance have icon/word.
6. Motion: enable reduced motion; confirm no animation.
7. Zoom 200% and 320px width; targets ≥44px.
8. Log each failure with WCAG success criterion number.

## Quality gates
- Every screen checked for all seven areas, or Unverified with reason.
- Each failure cites a WCAG 2.2 success criterion.

## Expected deliverables
Audit report per screen, issue-register rows, AC-11 result.

## Definition of done
No open S1 accessibility issues on affected journeys; AC-11 recorded with evidence.
