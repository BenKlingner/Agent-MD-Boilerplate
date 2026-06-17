# install-tools.md - Required Tooling

Everything needed to set up a project using this boilerplate. Usable by a human or an AI agent during initial setup. Verify each tool with the listed check command before relying on it.

## Required

| Tool | Purpose | Install | Verify |
|------|---------|---------|--------|
| **Node.js** (LTS, 20+) | Runtime for everything | https://nodejs.org or via [nvm](https://github.com/nvm-sh/nvm) | `node --version` |
| **Git** | Version control | https://git-scm.com | `git --version` |
| **Beads (`bd`)** | Task tracking (see beads.md) | https://github.com/steveyegge/beads — `go install` or release binary; then `bd init` in the repo | `bd --version` |
| **TypeScript** | Language/compiler (per-project dev dependency) | `npm install -D typescript` | `npx tsc --version` |

## Project Dependencies (installed during project init, not globally)

| Tool | Purpose | Docs |
|------|---------|------|
| **Next.js** (App Router) | Framework | https://nextjs.org/docs |
| **Tailwind CSS** | Styling | https://tailwindcss.com/docs/installation |
| **Clerk** | Authentication | https://clerk.com/docs |
| **Vitest** + React Testing Library | Unit tests | https://vitest.dev / https://testing-library.com |
| **Playwright** | E2E tests (`npx playwright install` to fetch browsers) | https://playwright.dev |
| **ESLint** + **Prettier** (or Biome) | Lint/format | https://eslint.org / https://prettier.io / https://biomejs.dev |
| **Husky** + **lint-staged** | Pre-commit hooks | https://typicode.github.io/husky / https://github.com/lint-staged/lint-staged |

## Optional / Tool-Specific

| Tool | Purpose | Docs |
|------|---------|------|
| **GitHub CLI (`gh`)** | PRs, issues, releases from terminal | https://cli.github.com |
| Agent skills/extensions | Code review, TS best practices, planning — whatever your AI agent tool offers | Tool-specific; use selectively per agents.md |

## Setup Checklist (new project)

1. Install/verify everything in **Required**.
2. Scaffold: `npx create-next-app@latest --typescript --tailwind --app`
3. Enable strict TypeScript (`"strict": true`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`).
4. Install and configure project dependencies above.
5. `bd init` and commit the `.beads/` directory.
6. Copy the boilerplate md files to the repo root.
7. Run the full gate once to confirm it works: `npm run lint && npm test && npm run build && npx tsc --noEmit`.
