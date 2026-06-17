# design-system.md - Design System & Reusability Rules

All UI must follow this design system for consistency across the boilerplate and future apps. Never invent new styles or components—reuse and extend existing ones.

**Core Principles:**
- Consistency: Same look/feel/behavior everywhere.
- Reusability: Small, composable, typed components.
- Accessibility: WCAG AA compliant (aria labels, keyboard nav, contrast).
- Responsiveness: Mobile-first, Tailwind or styled components.
- Simplicity: Minimal props, clear variants, no bloat.
- Performance: Memoize where needed, avoid unnecessary renders.

**Design Tokens (src/design-tokens.ts or Tailwind config):**
- Colors: Primary, secondary, success, error, neutral (semantic names).
- Typography: Headings, body, captions (font sizes, weights).
- Spacing: Consistent scale (0.25rem increments).
- Borders, shadows, radii.
- Define once and import everywhere.

**Component Rules (Strict):**
- All new UI goes in src/components/ (or features/ if domain-specific).
- Use existing primitives first (Button, Card, Input, Modal, etc.).
- Variants: Use props like `variant="primary|secondary|outline"`, `size="sm|md|lg"`.
- Props: Fully typed with interfaces. Required fields explicit. Defaults sensible.
- Composition: Prefer children + slots over prop drilling.
- Styling: Tailwind classes (or your chosen method). No inline styles unless dynamic.
- Naming: PascalCase, descriptive (e.g., UserProfileForm, not UPForm).
- State: Use controlled components. Integrate with your state management (Zustand/etc.).

**Component Creation Process:**
1. Check components-catalog.md for existing matches.
2. If new: Create small, testable component with a basic usage example.
3. Add to catalog with usage example.
4. Update task in Beads with reference.

**Common Components to Build/Reuse (initial boilerplate):**
- Button, Input, Textarea, Select, Checkbox, Toggle.
- Card, Modal, Toast, LoadingSpinner.
- Form wrappers, DataTable, etc.

**Do NOT:**
- Duplicate similar components.
- Hardcode colors/sizes.
- Skip tests or a11y.
- Add unapproved third-party UI libs (keep lightweight).

**Maintenance:**
- Update this file when evolving the system.
- Review existing components before new ones.
- Human flag for major design changes.
