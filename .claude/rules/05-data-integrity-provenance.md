# Data integrity and provenance

1. Every significant fact shows one of the four provenance states from PRD §8: Official, Document-supported, Owner-added, Unconfirmed. See `docs/STATE-MODEL.md`.
2. Demo or sample data must be labelled as such in the UI. Never label it "Official", "DVLA" or "DVSA" without qualification.
3. AI or imported output is always Unconfirmed until the owner confirms it.
4. Never silently overwrite owner-confirmed data. When official and owner dates differ, show both with their source and let the owner choose.
5. Every action, reminder and record names the correct car.
6. Never state a task is complete without owner confirmation.
7. In docs, label content Approved, Proposed or Unverified. Never invent product requirements, design tokens, technical capabilities, data sources or research results. If something is unknown, write that it is unknown.
8. Do not add real personal or vehicle data to the repo, fixtures or screenshots.
