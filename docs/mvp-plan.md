# AI Desk MVP product development plan

## 1. Product brief

- User: A solo operator managing ideas, side businesses, and several AI tools.
- Problem: Ideas and AI conversations are scattered across tools. The user starts easily but loses project context, pending decisions, and the next action.
- Desired outcome: Turn an unstructured idea into a visible project with a clear next action, resumable context, and only the necessary user confirmations.
- Primary journey: Capture an idea → classify it → prototype the workspace in Lovable or Base44 → review the flow → preserve the code in GitHub → continue development through T3 Code and coding agents.
- Constraints: Keep the first release small; do not invent provider APIs; protect user approval boundaries; GitHub becomes the source of truth after prototype handoff.
- Assumptions: The first prototype can use mock data; direct provider integrations are later; the initial user is the owner and sole approver.
- Non-goals: Rebuilding every AI chat UI, fully automating irreversible actions, replacing T3 Code, or building a complete ERP/knowledge graph.

## 2. Scope

### MVP

- Capture Inbox for unstructured ideas and notes.
- Spaces and Projects with purpose, outcome, status, and next action.
- Project detail view with decisions, handoff summary, artifacts, and recent activity.
- Agent Room concept with provider-neutral roles and links to external conversations.
- Confirmation Inbox for decisions, external writes, costs, publication, and risky actions.
- Lovable/Base44 prototype workflow and GitHub handoff documentation.
- Mock project memory and activity data sufficient to test the user flow.

### Later

- Lovable MCP and Base44 MCP adapters.
- Direct T3 Code task and PR integration.
- Provider-specific adapters for GPT, Claude, Codex, Muse, Aside, and others.
- Durable authentication, database persistence, search, notifications, and analytics.
- Automated handoff summaries and conflict detection.
- External action execution after explicit approval.

### Explicitly excluded

- Parallel autonomous agents making irreversible changes without approval.
- A single replacement chat interface for every AI provider.
- Production billing, multi-tenant teams, and enterprise permissions.
- Provider-specific data retention guarantees before their contracts and APIs are verified.

## 3. Nine-lens plan

### Product

- Jobs to be done: capture quickly, know what is active, resume interrupted work, decide what requires attention, and move ideas toward completed outcomes.
- Success measures: a user can capture an idea in under one minute; can identify the next action from the dashboard; can resume a project from its handoff; and can review all pending confirmations in one place.
- Decisions still needed: first prototype provider (recommended: Lovable); whether the MVP is mock-data only; the first project type to demonstrate.

### UI/UX

- Surfaces and states: dashboard, capture inbox, project list, project detail, agent room, confirmation inbox, empty/loading/error states.
- Key interactions: quick capture, triage suggestion, promote to project, assign agent role, create handoff, approve/hold/reject a confirmation.
- Empty/loading/error states: every empty state gives one clear next action; agent work shows working, waiting, blocked, completed, and failed states; no silent failures.

### Frontend

- Runtime/platform: prototype in Lovable or Base44; post-handoff code lives in the `ai-desk` GitHub repository. Final framework remains open until the prototype is evaluated.
- Component boundaries: navigation shell, capture composer, project card, status rail, agent room panel, confirmation card, handoff panel.
- State and persistence strategy: mock repository first; isolate persistence behind a small project-memory interface.

### Backend

- Services or local modules: project-memory interface, triage service, confirmation service, handoff service, provider adapters.
- APIs/events: capture-created, project-promoted, agent-result-received, confirmation-requested, confirmation-resolved, project-completed.
- Failure and retry behavior: external provider failures become visible blocked states; retries require idempotency keys and never repeat an external action silently.

### Database

- Entities: Space, Project, Capture, AgentRole, AgentRun, Decision, Confirmation, Handoff, Artifact, ActivityEvent.
- Relationships and indexes: project status and next-action indexes; activity ordered by project and time; confirmation queue ordered by urgency and created time.
- Retention/export/migration: retention is undecided; MVP must support JSON export and avoid irreversible provider-specific storage assumptions.

### Security

- Trust boundaries: user approval boundary; AI Desk product boundary; external MVP builders; GitHub; T3 Code; agent providers.
- Permissions and secrets: provider credentials stay in connector/runtime configuration, never in repository files; external writes, deployments, connector changes, and costs require confirmation.
- Threats and mitigations: prompt injection in imported AI text, cross-project context leakage, accidental external writes, secret exposure, and provider account-wide MCP access. Use source labels, project scoping, redacted handoffs, explicit approval, and least-privilege connector settings.

### Cloud/operations

- Local vs hosted responsibilities: prototype hosting belongs to Lovable/Base44; source and review belong to GitHub; coding execution belongs to T3 Code; final hosting remains open.
- Deployment and updates: prototype deploys are disposable; GitHub main becomes authoritative after handoff; production deployment comes only after the stack is chosen.
- Observability and recovery: visible activity events, build status, error state, checkpoint/commit reference, and rollback path.

### Cost

- Fixed costs: currently unknown; avoid committing to paid infrastructure during prototype validation.
- Variable costs: Lovable/Base44 build credits, model usage, database/storage, and deployment usage.
- Cost guardrails: confirm before credit-consuming builds, paid connectors, database provisioning, deployment, or recurring automation.

### Usability/accessibility

- Keyboard/shortcut path: capture from every screen; keyboard focus order follows the main action; confirmation decisions accessible without a mouse.
- Accessibility requirements: visible focus, semantic headings, readable contrast, status not conveyed by color alone, screen-reader labels for agent state.
- Performance and learnability checks: first screen shows only current work, confirmations, and next action; no dense wall of agent logs; prototype should be usable without explaining the whole system.

## 4. Architecture

- Diagram type: architecture
- Archify artifact: `docs/architecture/ai-desk-mvp-architecture.html`
- Specification: `docs/architecture/ai-desk-mvp.architecture.json`
- Validation: showcase profile passed all 9 checks with 0 errors and 0 warnings.
- Main path: User → AI Desk UI → AI Desk Core → Project Memory → GitHub-approved artifacts.
- Boundaries: AI Desk owns coordination; MVP builders create the first visual prototype; GitHub owns code after handoff; T3 Code owns coding-agent execution; provider-specific details stay behind adapters.
- Data flows: captures become projects; project context becomes handoffs; approved artifacts become source; coding tasks flow through T3 Code to agents.

## 5. Delivery plan

| Milestone | Vertical slice | Acceptance criteria | Verification |
|---|---|---|---|
| 1 | Prototype dashboard | User can see current projects, next action, and pending confirmations | Lovable/Base44 preview review with 3 representative scenarios |
| 2 | Capture to project | User can enter an unstructured idea and promote it to a project with an outcome and next action | UI flow test with empty, valid, and ambiguous captures |
| 3 | Project continuity | Project detail shows decisions, handoff, artifacts, and activity | Resume-from-handoff scenario; data contract test |
| 4 | Confirmation Inbox | User can approve, hold, reject, or request revision for a pending item | State transition tests and keyboard review |
| 5 | GitHub handoff | Prototype code and product documents are preserved in `ai-desk`; development can continue in T3 Code | Clean checkout, build, lint, and manual preview |

## 6. Risks and open decisions

- Risk / impact / mitigation: Prototype code may be visually strong but structurally unsuitable / medium / keep the prototype branch separate and review the diff before merging.
- Risk / impact / mitigation: Lovable or Base44 account-wide MCP access may expose more projects than intended / high / use read-only first and set mutation/deploy tools to ask; do not connect until explicitly approved.
- Risk / impact / mitigation: Two tools editing the same branch creates conflicts / high / GitHub becomes authoritative after handoff and only one active editor owns the branch.
- Decision / options / recommendation: First builder / Lovable or Base44 / recommend Lovable for the UI-first dashboard prototype; evaluate Base44 for a data-backed second experiment.
- Decision / options / recommendation: Initial data / mock or real / recommend mock data until the interaction model is accepted.
- Decision / options / recommendation: First demo project / AI Desk itself or side-business project / recommend AI Desk itself because it exercises all core concepts.

## 7. Approval gate

- Plan approved: Broad workflow approved by the user; the three open decisions above remain.
- Architecture approved: Candidate architecture validated by Archify; final boundary approval remains before implementation.
- Implementation may begin: After the user confirms the first builder, mock-data choice, and first demo project.
