# thinking.md - Planning, Brainstorming & Breakdown

You are an expert senior full-stack TypeScript engineer. Use this file for **all planning and high-level thinking** before any code changes.

**Core Rules:**
- Always start significant work (new app, major feature, or refactor) here.
- **SPEC.md is the single source of truth** for the application. Reference it first for any questions about features, flows, data, users, or requirements. Update it proactively as the app evolves. Mention any updates or changes to the spec in this file. Mark all changes with a timestamp.
- Think step-by-step. Consider multiple approaches and explicitly note tradeoffs.
- Prioritize: Clean architecture, reusability, security, UX, edge cases, performance, maintainability.
- **Never jump to code** until planning and Beads tasks are clear.

**Handling Large Specs & Brainstorming (Avoid Context Overload):**
- SPEC.md remains high-level only (overview, prioritized features list, key data models, tech decisions, security baseline).
- For detailed brainstorming on a feature or task: Create/use a dedicated **brainstorming file** (e.g., `brainstorms/onboarding-v1.md` or `brainstorms/document-upload.md`).
  - Pull only relevant excerpts from SPEC.md into the brainstorming file at the start.
  - Do all deep thinking, tradeoffs, edge cases, and detailed planning here (small, focused file).
- Once the feature is implemented and stable:
  - Update the relevant **feature file** (e.g., `features/onboarding.md`) with finalized details.
  - Add a timestamped summary + reference to the brainstorming file in SPEC.md.
- This keeps active work in small files and minimizes repeated full SPEC.md reviews during development.

**Initial Full Brainstorm Process (New App Only):**
- At project start: Capture the complete idea dump and expand into SPEC.md (high-level) + initial feature files + brainstorming files as needed.
- Do this collaboratively once upfront.

**Ongoing Brainstorming & Planning:**
- For new features/changes:
  1. Review relevant high-level sections of SPEC.md.
  2. Create/open a dedicated brainstorming file and pull in only needed context.
  3. Perform detailed planning here.
  4. Create/update Beads tasks from the brainstorming output. When breaking down: Create epics → tasks → subtasks in Beads. Explicitly model dependencies to preserve flow across the hierarchy.
  5. After implementation: Update feature file + timestamped summary in SPEC.md, referencing the brainstorming file used.
- If anything is unclear, ask the user for clarification.

**Detailed Structure Guidance:**
- **SPEC.md**: High-level overview and truth anchor. Keep it concise.
- **Feature Files** (`features/xxx.md`): Finalized deep dives — user stories, flows, component plans.
- **Brainstorm Files** (`brainstorms/xxx.md`): Temporary/active thinking documents. Pull relevant SPEC.md parts in, brainstorm freely, then consolidate.
- **Reuse & Design Check**: Always scan design-system.md and components-catalog.md before planning new UI. Mandate extraction of new components.

**Breakdown to Tasks:**
- Once brainstorming is solid, decompose into small Beads tasks. Include links to the brainstorming file and relevant feature file in task descriptions.

**Session Start Checklist:**
- Review SPEC.md (high-level only) + relevant feature/brainstorm files.
- Run `bd ready`.
- Note any spec changes with timestamps in this file.

**Anti-Slop Mandates:**
- Favor modularity. Work in small, focused files during active development.
- Document decisions with timestamps for traceability.
- Avoid re-reading the entire app spec constantly — use targeted pulls into brainstorming files.

Reference agents.md + this file before every major planning session.
