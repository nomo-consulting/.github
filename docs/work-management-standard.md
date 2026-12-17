# Organization Work Management Standard

- Status: Approved
- Version: 2.0
- Updated: 2026-12-16

## Purpose

This standard defines how Nomo Consulting tracks work in Linear and delivers it through GitHub repositories and pull requests.

Repository-specific rules may extend or override this standard when the exception is documented in that repository.

## Operating model

- Linear is the tracker for issues, projects, milestones, and client progress.
- GitHub holds code, canonical context, and pull requests. Pull requests are the preferred way to resolve issues and provide implementation evidence.
- Issues describe verifiable outcomes.
- Milestones represent verifiable delivery outcomes.
- SOWs and canonical project context in the repository remain the authority for scope and approved decisions. Linear never replaces them.

### What belongs in Linear

An item belongs in Linear when it has a deliverable for a client or for Nomo Labs, belongs to a project or milestone, or must stay as history or evidence. This includes non-development work such as proposals, client operations, content, and invoicing setup.

Personal tasks, errands, recurring reminders, and quick to-dos stay in TickTick. A business reminder in TickTick may point to its Linear issue.

### GitHub history

Closed GitHub issues and GitHub Projects from before the move to Linear stay in GitHub as read-only history. They are not imported into Linear. Link the repository from the Linear project instead. Open GitHub issues stay in GitHub until their project is planned in Linear.

## Workspace structure

Workspace: `nomo-labs`.

### Teams

| Team | Key | Holds |
| --- | --- | --- |
| Engagements | `ENG` | Every client engagement |
| Labs | `LAB` | Nomo Labs' own work: business, portfolio, website, internal tools |

Do not create a team per client.

### Projects

- One Linear project per client engagement (normally one SOW), in the Engagements team.
- One Linear project per internal outcome, in the Labs team.
- Each project links to its repository and SOW or scope document.
- A returning client gets a new project for each new engagement.
- Do not use initiatives or Customers to represent clients.

### Project labels

- Client projects use the client name in lowercase kebab-case, such as `lth`, `duno`, or `doctor-allways`. Create the label when the first engagement starts and reuse it for later engagements.
- Internal projects use `nomo-labs`.

### Planning

Each project plans its own issues when it starts. Do not bulk-create issues ahead of a project's planning.

## Shared taxonomy

All labels below are workspace labels shared by both teams. Groups are exclusive: an issue carries at most one label from each group.

### Type (required)

- `Task`: Documentation, context, configuration, maintenance, operations, or other non-feature work, including non-development work.
- `Bug`: Correction of unintended behavior.
- `Feature`: New user-facing or operational capability.
- `Solution Design`: Architecture, implementation approach, or technical design work that produces a versioned design artifact.

### Domain (required)

- `Strategy`
- `Design`
- `Frontend`
- `Backend`
- `DevOps`
- `Data`
- `Marketing`
- `Operations & Finance`

### Needs (only while current)

Use a Needs label only for a concrete required action that is not already represented by Type, Domain, Status, Priority, or milestone. An issue has at most one need at a time; choose the one that currently stops progress.

- `Input`: Missing information, content, assets, or access.
- `Approval`: An explicit decision or sign-off is required.
- `Deployment`: A release or environment action is required.

Remove the label as soon as the need is resolved.

### Internal

The ungrouped `Internal` label marks an issue in a client project that must not appear in client progress reports.

### Priority

Use Linear's built-in priority: `Urgent`, `High`, `Medium`, or `Low`. Leave it unset until the priority is known.

### Status

Both teams use the same workflow:

| Status | Use |
| --- | --- |
| `Triage` | New, unreviewed items |
| `Backlog` | Accepted but not scheduled |
| `Todo` | Ready and selected |
| `In Progress` | Being worked on |
| `Blocked` | Cannot progress. Add a comment with the blocker, who owns it (client, vendor, or internal), and the next action required to unblock it. |
| `Done` | Acceptance criteria met |
| `Canceled` | Rejected or obsolete |
| `Duplicate` | Duplicate of another issue |

Do not use a separate field or label for blockers. The comment and the issue history keep the record.

### Dates

Set an issue's due date only after scheduling is confirmed. Store schedule dates on milestones and projects, not in titles.

### Language

- Shared types, labels, statuses, and milestone conventions use English.
- Issue, comment, document, and pull-request content may use the project's working language.

## Capacity and archiving

The workspace plan allows 250 non-archived issues. Archived issues do not count toward that limit.

- Keep non-archived issues (open issues plus closed issues not yet archived) at or below **230**. The remaining 20 are reserved for triage and rapid planning.
- Check the shared **Capacity** view during weekly planning. Its count is the number measured against the cap.
- Both teams auto-archive closed issues after the shortest period Linear offers. Issues cannot be archived manually, so closed issues keep counting until that period ends.
- Leave auto-close off, so client work is never closed automatically.
- When a project closes, export its issues to CSV and store the export in the client repository's handover or context folder. Then mark the project completed so it archives.

## Issue creation standard

### Preferred repository outcome

Strongly prefer an issue whose expected outcome is a versioned change to:

- Code or tests.
- Canonical context, documentation, or decision records.
- Repository configuration, dependencies, CI/CD, templates, or workflows.

This preference is not a blocker. An operational issue without a repository change is allowed when it still has a concrete outcome, verifiable acceptance criteria, a clear owner, and durable completion evidence. Use TickTick for temporary reminders, and Linear documents or comments for meetings, follow-ups, or exploratory discussion that do not yet meet that threshold.

External operational work should produce a repository artifact when practical, such as configuration-as-code, a runbook, a decision record, or secret-safe verification evidence.

### Definition of ready

Before work begins, an issue must have:

- A project and expected outcome.
- A Type, Domain, Priority, and assignee.
- Clear scope, acceptance criteria, and validation expectations.
- A completed duplicate check.
- Known dependencies recorded as Linear relations, and blockers recorded as described under Status.
- A scope normally suitable for one coherent pull request.

A due date is required only after scheduling is confirmed. A milestone is required only after the delivery outcome has been selected.

### Required issue content

- **Outcome:** The concrete result expected.
- **Context:** Why the change or outcome is needed.
- **Scope:** What is included.
- **Acceptance criteria:** Verifiable conditions for completion.
- **Validation:** Tests or evidence required from the resolving pull request or operator.
- **Dependencies:** Related issues, systems, or required inputs.
- **References:** Relevant SOW, context, design, or incident material.
- **Out of scope:** Include only when needed to protect the boundary.

Issue titles state the outcome without type, domain, or workflow prefixes. For example, use `Add quote-request validation`, not `Feature: Add quote-request validation`. Titles in client projects must be readable by the client, because they appear in progress reports.

### Definition of done

- The resolving pull request is merged, or an approved operational exception has durable completion evidence.
- Acceptance criteria are satisfied.
- Validation evidence is recorded.
- Tests and documentation are updated where applicable.
- Canonical context is updated when behavior or decisions changed.
- The issue is moved to `Done`.

Move an issue to `Canceled` or `Duplicate` when it is rejected, obsolete, or a duplicate. Do not present it as delivered.

## Pull-request standard

### Relationship to issues

One issue should normally map to one coherent pull request. A pull request may resolve multiple issues only when:

- The changes are technically inseparable.
- They share the same validation and rollback boundary.
- Reviewing them together remains clear.
- Every linked issue's acceptance criteria are fully satisfied.

Linear links pull requests through the GitHub integration:

- Use the branch name Linear suggests for the issue, which contains the issue ID.
- In the pull-request description, use one closing reference for every issue the pull request fully resolves:

```text
Fixes ENG-12
Fixes ENG-15
```

- Use `Refs ENG-12` for a partial or supporting pull request. Only the final resolving pull request uses a closing word such as `Fixes`, `Closes`, or `Resolves`.

### Pull-request requirements

- Keep one coherent outcome per pull request.
- Open a draft pull request until it is ready for review.
- Summarize the outcome and material changes.
- Link all resolved and referenced issues.
- Provide validation evidence and screenshots when applicable.
- Identify material risks and rollback steps.
- Update tests, documentation, and canonical context when required.
- Never include credentials, secrets, or sensitive client data.

## Milestone convention

Use Linear project milestones:

- `01 - Setup & Discovery Complete`
- `02 - Solution & Design Approved`
- `03 - Implementation Complete`
- `04 - Validation Complete`
- `05 - Launch Ready`
- `06 - Delivery & Handover Complete`

Projects may omit milestones that do not apply while preserving the numbering of those they use. Store schedule dates in milestone target dates rather than milestone titles.

## Documents and decisions

- The project description summarizes the SOW (outcome, scope, exclusions, milestones) and links to the repository SOW.
- Linear documents hold working material: discovery notes, meeting notes, client questions, and drafts.
- Approved decisions and finished designs move into the repository's canonical context. The Linear document then links to the repository file.

## Client progress reports

Client engagements receive a progress report for the client, as a 1–2 page PDF.

- **Cadence:** every 2 weeks, and when each milestone completes.
- **Language:** the client's working language, one language per client.
- **Narrative:** before each report, the project lead writes a Linear project update with health (on track, at risk, or off track) and a short summary written for the client. It is the dated record of what the client was told. Meeting transcripts are not a source.
- **Data:** milestone progress, issues completed this period, work in progress and next, open issues with `Needs: Input` or `Needs: Approval` ("What we need from you"), and blocked issues with their next action. All of it comes from Linear.
- **Exclusions:** issues labelled `Internal` never appear in a report.
- **Review:** the project lead reviews every report before it is sent.

## Governance

- Apply taxonomy changes idempotently and validate existing usage before retiring labels or changing statuses.
- Do not migrate existing work into Linear without an explicit item-by-item mapping and reconciliation.
- Review this standard when Linear changes its plan limits, archiving behavior, or GitHub integration.
