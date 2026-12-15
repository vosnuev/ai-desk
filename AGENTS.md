# AI Desk agent guidance

## Product boundary

AI Desk manages ideas, projects, agent roles, shared context, approvals, and execution state. T3 Code manages coding-agent execution, branches, and pull requests.

## Working principles

- Optimize for a clear next action, not maximum information density.
- Preserve user intent and source context when handing work between agents.
- Treat external actions, costs, publication, deletion, and irreversible changes as confirmation-required.
- Prefer small vertical slices that are demonstrable end to end.
- Record hard-to-reverse architectural choices in `docs/adr/`.
- Keep domain language in `GLOSSARY.md`.

## Verification

Every feature should have a visible completion state and a resumable handoff summary. Security-sensitive changes require focused review before implementation is considered complete.

## Product development workflow

For every new product capability, substantial feature, or refactor:

1. Start with a concise product brief and identify open decisions.
2. Plan across product, UI/UX, frontend, backend, database, security, cloud/operations, cost, and usability/accessibility.
3. Label scope as MVP, later, or explicitly excluded.
4. Create and validate an Archify architecture, workflow, sequence, dataflow, or lifecycle diagram before implementation.
5. Pause for user approval when a product, architecture, data, or external-service decision is unresolved.
6. Implement approved work as small vertical slices with acceptance criteria, tests, and verification results.

T3 Code remains an adapter boundary for coding-agent execution; do not couple the product domain directly to its internal implementation.
