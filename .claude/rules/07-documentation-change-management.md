# Documentation and change management

## Working process (mandatory for substantial work)

1. Understand the requirement; restate it and name its source.
2. Review existing functionality in code and Figma.
3. Consult the relevant `docs/` files (see `CLAUDE.md`).
4. Audit the affected journeys against the 12 acceptance criteria.
5. Propose a solution, with options where a choice changes the product or design.
6. Obtain Jimmy's approval where `CLAUDE.md` lists a checkpoint. Do not implement before approval.
7. Implement.
8. Run functional tests (build, type check, regression checklist).
9. Run visual and accessibility QA.
10. Validate the UX acceptance criteria; nothing is complete while any applicable criterion is Fail or Unverified.
11. Update documentation.
12. Record changes in `docs/CHANGELOG.md` (and the issue register).

Small fixes (typos, one-line bug fixes that change no behaviour) may skip steps 5–6 but not 8–12.

## Documentation rules

- Update the affected doc in the same PR as the code.
- Keep labels honest: Approved, Proposed, Unverified. Promote to Approved only with a cited source or Jimmy's decision.
- Do not delete history; mark superseded content and say what replaced it.
- Keep `CLAUDE.md` short; detail goes in `docs/`.
- Design decisions made in Figma are also logged in the Notion PRD Change Log; link, don't duplicate.
- Agents and skills must not change product or design decisions. They record proposals for Jimmy.
