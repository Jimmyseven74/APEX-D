# APEX DREAMS — Digital Garage

Coded prototype of Digital Garage (React 18 + TypeScript + Vite, deployed on Vercel). All vehicle data is demo data (`src/lookup.ts`); there is no backend, auth, persistence or live DVLA/DVSA integration. See `README.md` to run it.

## Source-of-truth labels

Every statement in `docs/` carries one of these labels. Keep them accurate.

- **[Approved]**: written in an approved source (PRD V1.2, a decision Jimmy confirmed, or a recorded Figma/Notion changelog decision).
- **[Proposed]**: a recommendation that still needs Jimmy's approval.
- **[Unverified]**: an observation or claim nobody has checked yet.

Never present Proposed or Unverified content as Approved. Never invent requirements, tokens, capabilities or research results. If a source is missing, say so.

## Product vision [Approved, PRD V1.2]

"Everything about your cars. All in one place." Ownership first, enthusiasm optional. The first experience must answer: What cars do I have? What needs my attention? Where is everything about them?

## Target audiences [Approved, PRD V1.2 §2]

1. Primary: everyday and family car owners (MOT, tax, insurance, servicing, documents, reminders).
2. Secondary: enthusiast owners (service and modification history).
3. Secondary: collectors and multi-car owners (overview, provenance, manual entry for classics and imports).

## Product principles [Approved, PRD V1.2]

- Practical value before account creation; progressive setup; optional fields never block.
- Every significant fact shows its source (Official, Document-supported, Owner-added, Unconfirmed). AI output is never official. Never overwrite owner-confirmed data silently.
- Every action names the correct car.
- Plain language; no specialist knowledge needed.
- Status is never shown by colour alone.

## Mandatory development rules

- Follow the working process in `.claude/rules/07-documentation-change-management.md` for all substantial work (understand → review → consult docs → audit journeys → propose → approve → implement → test → visual/a11y QA → validate criteria → update docs → record changes).
- Read the relevant `docs/` file before related work (table below). Rules in `.claude/rules/` load automatically and are binding.
- Do not change application behaviour outside the scope Jimmy approved.
- Keep demo data clearly labelled as demo or sample data in the UI.

## Design system requirements

Figma file **APEX DREAMS — Design System v01** is the design source of truth. Use tokens from `src/styles.css` (mapped to Figma variables); no new hard-coded colours, sizes or easing. Details: `docs/DESIGN-SYSTEM.md`.

## UX acceptance criteria

The 12 UX flow acceptance criteria in `docs/UX-ACCEPTANCE-CRITERIA.md` are mandatory quality gates. A journey is complete only when every applicable criterion is **Pass**; Fail or Unverified blocks completion. Note: the current 12 are a **[Proposed]** set until Jimmy approves them or supplies the redesign brief.

## Human approval checkpoints (Jimmy)

Stop and ask before:

1. Any product requirement, scope or priority change.
2. Any new or changed journey, navigation pattern or screen structure.
3. Any new token, component or variant, or a change to an existing one.
4. Architecture, dependency, framework or data-model changes.
5. Marking a journey complete or a release ready.
6. Anything irreversible or public: deploys to production, pushes to `main`, messages outside the project, Figma writes to the main file.

## Testing requirements

- `npm run build` must pass. There is no automated test or type-check script yet (see `docs/QA-REGRESSION.md`).
- Run the manual regression checklist in `docs/QA-REGRESSION.md` for every affected journey.
- Run visual and accessibility QA (WCAG 2.2 AA) on changed screens at 375px width and with reduced motion on.

## Documentation maintenance

- Update the affected `docs/` file in the same change as the code.
- Log every change in `docs/CHANGELOG.md`; log UX problems in `docs/UX-ISSUE-REGISTER.md`.
- Keep this file short; put detail in `docs/`.

## Where to look

| Work | Read first |
| --- | --- |
| Any UX change | `docs/UX-ACCEPTANCE-CRITERIA.md`, `docs/CANONICAL-FLOWS.md` |
| Redesign programme | `docs/UX-REDESIGN-BRIEF.md` |
| Screen states, data, provenance | `docs/STATE-MODEL.md` |
| Styling, components, Figma | `docs/DESIGN-SYSTEM.md` |
| Known problems | `docs/UX-ISSUE-REGISTER.md` |
| Research | `docs/USABILITY-TEST-PLAN.md` |
| Testing, release | `docs/QA-REGRESSION.md` |
| History | `docs/CHANGELOG.md` |

External sources: Notion "APEX DREAMS — Digital Garage PRD (V1.2)" and "Apex Dreams — PRD Change Log"; Figma file key `tJ3VknuWW4sJCRY83G66gd`.

## Skills and agents

Skills live in `.claude/skills/` (invoke with `/<skill-name>`). Specialist agents live in `.claude/agents/`; the `product-lead` agent coordinates them and consolidates findings. Agents recommend; Jimmy decides.
