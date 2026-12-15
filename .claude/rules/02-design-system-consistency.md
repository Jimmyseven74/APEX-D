# Design system consistency

1. Figma "APEX DREAMS — Design System v01" is the source of truth. Read `docs/DESIGN-SYSTEM.md` before styling work.
2. Use existing CSS variables in `src/styles.css`. Do not add hard-coded colours, radii, shadows, easing or durations. If a value is missing, stop and propose a token; do not invent one.
3. Reuse existing components and classes before creating new ones. A new component, variant or token needs Jimmy's approval and must exist in Figma first.
4. Keep the Figma variable name in a comment next to each CSS variable.
5. Motion: only the two easing tokens; nothing longer than 300ms; exits about 20% faster; honour `prefers-reduced-motion`.
6. Heritage Green is the only product accent. Racing Blue is for focus/info only. Status is always icon + word.
7. When code and Figma disagree, log it in `docs/UX-ISSUE-REGISTER.md` and ask which side changes. Never "fix" Figma to match code without approval.
8. Never claim a Figma integration (Code Connect, token sync) exists unless you have checked it in this session.
