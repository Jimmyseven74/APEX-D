---
name: typography-layout-qa
description: Visually check screens for type scale, spacing, alignment, wrapping, overlap and responsive behaviour against Figma. Use after UI changes or when something "looks off".
---

# Typography and layout QA

## Purpose
Catch visual and layout defects before review: wrong type styles, spacing drift, clipping, overlap and broken responsive behaviour.

## When to use
After any UI change; before a Figma-to-code PR is marked ready; when a screen looks wrong.

## Required inputs
- Screens or journey steps to check, the build (local `npm run dev` or Vercel preview URL), matching Figma node IDs.

## Relevant documentation
`docs/DESIGN-SYSTEM.md`, rule `03-typography-layout-qa`, rule `04-accessibility`.

## Execution process
1. Get the Figma reference: `get_screenshot` and `get_variable_defs` for each node.
2. Capture the built screen at 375px, 320px and 480px (browser tool or Playwright).
3. Compare type style, size, weight, line height, tracking; spacing on the 4px grid; radii; alignment.
4. Stress test: long make/model, long registration, empty states, 200% zoom, toast + tab bar + sheet together.
5. Check fixed elements against safe areas and content.
6. Record each mismatch with screenshot pair and node ID.

## Quality gates
- Every checked screen has a side-by-side comparison.
- No clipping or overlap of registration, dates, status or primary actions.
- Targets ≥44px.

## Expected deliverables
QA report with screenshot pairs, mismatch list, and issue-register rows.

## Definition of done
All S1/S2 layout defects fixed or logged; AC-12 and the layout part of AC-11 recorded.
