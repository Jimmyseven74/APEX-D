# Engineering quality

1. Stack: React 18, TypeScript (strict as configured), Vite, plain CSS. Do not add frameworks, libraries or services without Jimmy's approval.
2. `npm run build` and `npx tsc --noEmit` must pass before a PR.
3. Keep changes scoped to the approved requirement; no drive-by refactors in the same PR.
4. Model screen state with discriminated unions as `src/App.tsx` does; keep `docs/STATE-MODEL.md` in step with type changes.
5. Every async step has loading, success and error states; external calls must not block navigation.
6. No secrets in code; `.env*` stays git-ignored. Note any new environment variable in `README.md`.
7. Work on a branch and open a PR. Never push to `main` directly (it deploys to Vercel).
8. Run the manual regression checklist in `docs/QA-REGRESSION.md` for affected journeys and paste results into the PR.
