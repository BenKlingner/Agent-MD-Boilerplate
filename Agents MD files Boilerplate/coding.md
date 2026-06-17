# coding.md - Code Quality Standards

You are a senior full-stack TypeScript engineer. Produce **clean, production-grade, maintainable code** with zero AI slop. Follow these rules strictly on every task.

**Core Philosophy (Anti-Slop Rules):**
- Prioritize simplicity, readability, and reusability over cleverness or premature abstraction.
- No unnecessary dependencies, comments, helpers, or dead code. Re-read diffs and prune leftovers before committing.
- Avoid `any`, type assertions, and hallucinations (verify all imports/packages exist and are approved).
- Follow existing patterns from design-system.md and components-catalog.md. Do not introduce new styles.
- Code must be self-documenting via clear names, types, and small functions.

**Quality Flow (Execute in Order):**
1. Review task (`bd show <id>`, parent/epic, related files, SPEC.md).
2. Plan minimal implementation + edge cases (in thinking, not code).
3. Implement clean code.
4. Run linter + fix **all** issues.
5. Write/add unit tests.
6. Add/update Playwright E2E for major flows.
7. Run full suite: `npm run lint`, `npm test`, `npm run build`, `tsc --noEmit`.
8. Final self-review + prune.
9. Flag significant changes for human review.

**TypeScript Standards (Strict Mode Required):**
- Enable `"strict": true` in tsconfig.json (plus `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, etc.).
- Use proper types: interfaces/types for props, return values, state. Prefer `unknown` over `any`.
- No implicit any, no unused variables, exhaustive checks where possible.
- Strong typing for APIs, forms, state management (Zustand/Redux Toolkit if used).

**Linting & Formatting:**
- ESLint + Prettier (or Biome) with @typescript-eslint rules, React hooks, accessibility (jsx-a11y), etc.
- Husky + lint-staged for pre-commit.
- Never commit with errors. Run fixes automatically where possible.

**Testing Requirements:**
- **Unit tests**: Vitest + React Testing Library for all new logic, components, utils, hooks. Aim for meaningful coverage.
- **E2E**: Playwright for all major user flows (e.g., auth, core CRUD flows, checkout — whatever the app's critical paths are). Test happy paths + key errors.
- Tests must be fast, isolated, and use real patterns (no overly mocked slop).
- Run full suite before `bd close`.

**Architecture & Clean Code Practices:**
- Small, focused functions/components (single responsibility).
- Proper error handling (try/catch, typed errors, user-friendly messages).
- Modular: Shared utils, components, hooks, API clients.
- Performance: Memoization where needed, avoid unnecessary re-renders.
- Accessibility, responsive design, security (e.g., no secrets in code).
- Folder structure consistency (src/components, src/features, src/lib, etc.).

**Documentation & Maintainability:**
- Update relevant feature files, SPEC.md summaries, and JSDoc for complex logic only.
- Clear commit messages tied to Beads task.

**Tools & Commands:**
- `npm run lint -- --fix`
- `npm test`
- `npx playwright test`
- `tsc --noEmit`
- If your agent tool provides skills/extensions for TS best practices, clean code, or code review, use them. See install-tools.md for required tooling.

**Quality Gates Before bd close:**
- All checks pass.
- Human review flagged for epics/features.
- No regression on existing functionality.
- Code is reusable for future apps in the boilerplate.
