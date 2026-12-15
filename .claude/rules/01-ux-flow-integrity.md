# UX flow integrity

Applies to any change that affects what a user sees or does.

1. Before changing a journey, read `docs/CANONICAL-FLOWS.md` and the Figma page for that journey. Do not invent steps, screens or navigation that are not in Figma or the PRD.
2. The 12 criteria in `docs/UX-ACCEPTANCE-CRITERIA.md` are **mandatory quality gates**. Assess every affected journey against all 12 and record Pass, Fail, Unverified or N/A with evidence.
3. **No journey may be marked complete, done or ready while any applicable criterion is Fail or Unverified.** Say plainly which criteria block it. Only Jimmy can waive a Fail, and the waiver goes in `docs/CHANGELOG.md`.
4. Keep the navigation rules: Root/Back/Close top bars, tabs open their root, Back and Close return to the origin, sheets dismiss with scrim, × or Back.
5. Every path needs a way forward and a way out: no dead ends, dead taps or unreachable screens. Intentionally inert controls must be listed as such.
6. Preserve the journey hand-offs listed in `docs/CANONICAL-FLOWS.md`.
7. A change to a journey's steps, order or structure needs Jimmy's approval before implementation.
