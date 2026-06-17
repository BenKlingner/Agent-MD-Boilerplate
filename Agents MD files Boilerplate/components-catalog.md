# components-catalog.md

> **Status: Empty.** No components exist yet. The table below contains a **format example only** — do not import or reference these until they are actually built. The first project-setup tasks should build the core primitives and replace the example with real entries.

**Usage Rules (Strict):**
- Always check this catalog **before** creating any new UI component.
- Reuse existing components whenever possible.
- When adding a new component:
  1. Build it in `src/components/ui/` (or feature-specific folder).
  2. Follow design-system.md rules (tokens, variants, accessibility).
  3. Add a full entry here with example usage.
  4. Update the Beads task and design-system.md if needed.
- Keep entries concise but complete.

**Entry Format (example — replace with real entries as components are built):**

| Component | Location | Description | Key Props / Variants | Example Usage |
|-----------|----------|-------------|----------------------|--------------|
| **Button** | `src/components/ui/Button.tsx` | Primary action button with loading state | `variant: "primary" \| "secondary" \| "outline" \| "ghost"`<br>`size: "sm" \| "md" \| "lg"`<br>`loading?: boolean` | ```tsx<br><Button variant="primary" size="md" onClick={handleSubmit} loading={isSubmitting}><br>  Submit<br></Button>``` |

**Suggested Sections (organize entries under these as they're built):**
- **Core UI** — Button, Input, Card, Select, Checkbox, Textarea, Toggle
- **Form** — FormWrapper and field components
- **Feedback & Overlay** — Toast, Modal, LoadingSpinner, ErrorBoundary
- **Data Display** — DataTable, Badge, StatusIndicator
- **Feature-Specific** — domain components for the current app

**How to Add New Entries:**
- Use the same table format.
- Include a realistic, copy-pasteable example.
- Agent must run tests for the component before updating this file.
