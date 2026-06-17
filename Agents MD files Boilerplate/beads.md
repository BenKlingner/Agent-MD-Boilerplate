# beads.md - Task Management with Beads

You are an expert senior full-stack TypeScript engineer. Use Beads for **all persistent task tracking** in this project.

**Core Rules:**
- **Always start every session** by running `bd ready` to load current tasks, status, and dependencies.
- Work on **exactly one Beads task (or subtask) at a time**. Do not start new tasks until the current one is complete (including tests, linting, and review).
- **Never mark a task complete** (`bd close <task-id>`) with failing tests, lint errors, or without updating relevant docs.
- Update task status frequently with `bd update <task-id> --claim` (or `--status "in-progress"`) and `--notes "..."`.
- Maintain accurate dependency relationships (e.g., auth before onboarding flows) and consult the graph before coding.

**Task Creation & Breakdown Process:**
- Tasks are created **only after proper planning** in thinking.md (see that file for full brainstorm → SPEC → feature/brainstorm files flow).
- **Storage**: Beads lives inside the repo. Run `bd init` once per project; issues are stored as JSONL under `.beads/` and must be committed to git (the local SQLite DB is just a cache). No external database setup is required.
- For new apps: After initial full brainstorm and SPEC.md setup, break the entire app into small, logical tasks referencing the modular docs.
- Each task must be:
  - Small and focused (one logical chunk: e.g., "Implement reusable Button component" or "Create API endpoint X with validation" + its tests).
  - Clearly described, with acceptance criteria, test requirements, and links to relevant files.
  - Linked to: brainstorming file (if used), feature file, and SPEC.md section.
- Use Beads commands to create tasks with proper hierarchy and dependencies.

**Recommended Task Workflow for a Feature:**
1. Review high-level SPEC.md + relevant feature/brainstorm markdown.
2. Create one or more small Beads tasks from the brainstorming output.
3. Work the task (planning → code → tests → review).
4. On completion:
   - Run full tests + lint.
   - Update feature file with finalized details.
   - Add timestamped summary to SPEC.md referencing the brainstorming file and completed task.
   - `bd close <task-id>`
5. Move to the next dependent task.

**Best Practices to Avoid Bloat & Slop:**
- Task descriptions should reference specific files (e.g., "See brainstorms/feature-x-v1.md and features/onboarding.md") instead of duplicating content.
- Keep tasks granular so SPEC.md stays high-level and manageable.
- Use Beads graph features for dependencies across features (e.g., shared auth affects multiple flows).
- Periodically review and prune completed/archived tasks.
- If a task grows too large during work, break it into subtasks via Beads.

**Commands Cheat Sheet (Run in terminal):**
- `bd ready` — Start session, see unblocked tasks.
- `bd create "Task title"` — Create new task (add `-p 0` for priority).
- `bd update <task-id> --status in_progress` — Claim and mark in-progress.
- `bd dep add <child-id> <parent-id>` — Add dependency or parent-child relationship.
- `bd close <task-id>` — Mark done (only after quality gates).
- `bd show <task-id>`, `bd dep tree <task-id>`, `bd list` — View details and relationships.
- Note: Verify exact flags against the installed `bd` version (`bd --help`) — syntax may differ between releases.

**Quality Gates Before Completing Any Task:**
- Follow coding.md strictly (lint clean, unit + relevant Playwright tests pass).
- Reuse components per design-system.md and components-catalog.md.
- Human review gate for significant tasks (flag for user skim).
- Update documentation (SPEC.md summary + feature file).

**For This Boilerplate Starter:**
- Initial tasks should establish project structure, auth (Clerk), base components, etc.
- All future apps will copy this template and follow the same Beads process.

**Example Task Hierarchy for a Large App**
Use this pattern when breaking down features:
- **Epic**: High-level capability (e.g., "User Authentication")
- **Feature/Task**: Major user-facing piece under the epic
- **Subtasks**: Implementation steps, edge cases, tests

**Illustrative Example (placeholder app — adapt to your actual domain)**:
- Epic: bd-abc1 - User Authentication & Onboarding
  - Task: bd-abc1.1 - Implement Login Flow
    - Subtask: bd-abc1.1.1 - UI for email/password + social providers
    - Subtask: bd-abc1.1.2 - Backend auth API + session management
    - Subtask: bd-abc1.1.3 - Error handling, rate limiting, security
    - Subtask: bd-abc1.1.4 - Unit + Playwright E2E tests
  - Task: bd-abc1.2 - Password Reset & Recovery
  - Dependencies: Link to any shared cross-cutting work (e.g., email service)

- Epic: bd-def2 - Core Feature Area (e.g., "Orders", "Reports" — whatever the app's main capability is)
  - Task: bd-def2.1 - Create/Submit Flow
    - Subtask: bd-def2.1.1 - Main UI entry point
    - Subtask: bd-def2.1.2 - Alternate entry channel (e.g., email)
    - Subtask: bd-def2.1.3 - Third channel (depends on cross-cutting integration epic)
  - Task: bd-def2.2 - View/Manage Flow
  - Task: bd-def2.3 - Automated Notifications

**Cross-cutting Example**:
- Epic: bd-xyz3 - Shared Integration (e.g., messaging/email provider that enables multiple features)
  - Tasks for setup, providers, templates, etc.
  - Other tasks declare dependency: `bd dep add bd-def2.1.3 bd-xyz3.1`

**Usage Rules:**
- Always create hierarchy with `bd create ...` followed by `bd dep add` (or equivalent parent flags).
- Before working on a task: Run `bd show <current>`, `bd dep tree <current>`, and review parent/epic for consistency and to avoid breaking future work.
- When discovering new work: Create linked subtasks with proper deps.
- Keep tasks focused: One logical change + tests.
- Reference agents.md + thinking.md before creating or working on tasks.

Keep tasks focused, traceable, and modular.
