# ADR 0001: Use T3 Code as the coding-agent execution layer

## Status

Accepted for the initial architecture.

## Context

The user wants to coordinate GPT, Claude, Codex, Muse, Aside, and other AI tools without losing project context. T3 Code already provides a control plane for coding agents, including agent threads and repository-oriented execution.

## Decision

AI Desk will own ideas, spaces, projects, agent roles, shared memory, handoffs, approvals, and execution state. T3 Code will be treated as an execution adapter for coding-agent work, branches, and pull requests.

## Consequences

- AI Desk does not need to reproduce T3 Code's coding interface.
- Project context must be represented in provider-neutral documents and events.
- Integration can begin with links, summaries, and artifacts before direct APIs.
- External actions from either layer remain subject to the Confirmation Inbox.
