# QA and regression

## Current tooling [as built]

- `npm run build` (Vite build). There is **no** test runner, type-check script, linter or accessibility tooling in `package.json`.
- Vite builds without type-checking, so type errors do not fail the build. Run `npx tsc --noEmit` by hand.
- Vercel deploys every push to `main`.

Adding tooling (e.g. `tsc --noEmit` script, Vitest + Testing Library, Playwright, axe) is a dependency change and needs Jimmy's approval [Proposed].

## Before every PR

1. `npm install && npm run build` passes.
2. `npx tsc --noEmit` passes.
3. Manual regression for every affected journey (below), at 375px width.
4. Visual check against the Figma frame(s) changed.
5. Accessibility check: keyboard only, screen reader spot-check (VoiceOver), reduced motion on, 200% zoom.
6. Acceptance criteria assessment (`UX-ACCEPTANCE-CRITERIA.md`) for each affected journey.

## Manual regression checklist [as built behaviour]

Derived from reading the code on 15 Dec 2026; it has not been run against the deployed build yet [Unverified]. Correct any line that does not match on the first run.

**J1 onboarding**
- [ ] Empty or implausible reg shows an inline error (`role="alert"`); field is marked invalid.
- [ ] `AB12 CDE` → loading skeleton → confirm card shows VW Golf, MOT "Due soon", tax "Up to date", labelled sample data.
- [ ] A reg containing `ZZ` → "We couldn't find …" → manual entry keeps the reg.
- [ ] Save → sign-up → vehicle page; reminder offer slides up after ~0.6s only when an MOT or tax date exists.
- [ ] "Not now" and scrim tap close the offer and show the saved toast; notifications-off path works.

**J2 multiple cars**
- [ ] Add `CD34 EFG` from Home or My Garage; it appears in both.
- [ ] Home lists due items soonest first and names each car; all-clear state shows when nothing is due.
- [ ] Opening an item opens the right car; Back returns to the origin tab.

**J5 reminder actions**
- [ ] Tapping MOT or tax on the vehicle page opens the actions sheet.
- [ ] Update date: same as official saves directly; different date shows the compare step with both sources.
- [ ] Mark as done → next date; Snooze (Tomorrow, Next week, Pick); Turn off.
- [ ] Toasts name the car; "View on Home" works.

**J3 documents**
- [ ] "Add a document" opens the upload sheet; a chosen file appears in the Documents list.

**Global**
- [ ] Tab bar hidden before sign-up and in task flows; shown on tab roots and drill-downs.
- [ ] Sign out returns to onboarding and clears cars.
- [ ] Reduced motion: no animation; sheets close instantly.
- [ ] No console errors.

## Release readiness

Use `/release-readiness`. PRD §15 lists the production launch checklist [Approved]; most items need a backend and are not testable in this prototype.
