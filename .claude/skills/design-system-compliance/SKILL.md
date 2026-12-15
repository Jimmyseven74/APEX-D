---
name: design-system-compliance
description: Check code or Figma frames against the APEX DREAMS design system v01 for tokens, components, variants and motion, and list drift. Use when reviewing styling changes or before a Figma-to-code PR.
---

# Design system compliance

## Purpose
Find any use of values, components or patterns that are not in the design system, and any drift between Figma and code.

## When to use
Reviewing a PR that touches CSS or components; after Figma updates; periodic drift checks.

## Required inputs
- Files or diff to review, and/or Figma node IDs.

## Relevant documentation
`docs/DESIGN-SYSTEM.md`, rule `02-design-system-consistency`, Figma file `tJ3VknuWW4sJCRY83G66gd` (Foundations and component pages).

## Execution process
1. List every colour, size, radius, shadow, duration and easing in the changed code (`grep` for `#`, `rgb`, `px`, `ms`, `cubic-bezier`).
2. Flag any literal not using a CSS variable.
3. For each CSS variable used, confirm its Figma mapping comment; spot-check values with the Figma `get_variable_defs` tool on a relevant node.
4. Check component usage against the component table; flag new components or variants.
5. Check motion against the two-curve, ≤300ms rule and reduced-motion handling.
6. Check status uses icon + word and accent use follows colour rules.

## Quality gates
- Zero new hard-coded design values without an approved token.
- Every new component or variant exists in Figma.
- Figma values checked in this session, not assumed.

## Expected deliverables
Compliance report: violations (file:line), drift list (Figma vs code), proposed tokens for Jimmy's decision.

## Definition of done
Violations fixed or logged in `UX-ISSUE-REGISTER.md`; AC-12 result recorded.
