---
name: figma-to-code
description: Implement an approved Figma frame or component from APEX DREAMS Design System v01 in this React/Vite codebase using existing tokens and components. Use when building UI from a Figma link or node.
---

# Figma-to-code implementation

## Purpose
Build approved Figma designs faithfully, reusing the codebase's tokens and components, with no invented values.

## When to use
When Jimmy approves a Figma frame, component or journey change for build.

## Required inputs
- Figma URL or file key + node ID(s), confirmed as approved.
- The journey and acceptance criteria affected.

## Relevant documentation
`docs/DESIGN-SYSTEM.md`, `docs/CANONICAL-FLOWS.md`, `docs/STATE-MODEL.md`, rules `02`, `03`, `04`, `06`. Figma plugin skill `figma-design-to-code` (load it before `get_design_context`).

## Execution process
1. Confirm the design is approved and in scope.
2. Start a Figma session, then read the node with `get_design_context`, `get_screenshot` and `get_variable_defs`.
3. Map every Figma variable to an existing CSS variable. Missing token → stop and propose it.
4. Map every Figma component to an existing code component/class. Missing component → propose before building.
5. Implement states as discriminated-union members (see `STATE-MODEL.md`), including loading, error and empty.
6. Apply motion tokens and reduced-motion handling.
7. Run `typography-layout-qa`, `accessibility-audit` and `functional-regression-testing`.
8. Update docs and `CHANGELOG.md`; list Figma node IDs in the PR.

## Quality gates
- Output treated as a reference: no raw absolute-positioned dumps or generated hard-coded values left in code.
- Build and type check pass.
- Visual comparison done for every implemented frame.

## Expected deliverables
Code change on a branch, PR with node IDs, screenshots and criteria assessment.

## Definition of done
PR open with all applicable criteria Pass (or blockers listed), docs updated, Jimmy asked to review.
