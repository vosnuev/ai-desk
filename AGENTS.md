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
