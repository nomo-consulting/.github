# Organization Project Setup Specification

- Status: Approved
- Version: 2.0
- Updated: 2026-12-16

## Purpose

This specification describes how to set up, run, and close a project in the `nomo-labs` Linear workspace. The [Organization Work Management Standard](work-management-standard.md) defines the shared taxonomy; this document does not redefine it.

GitHub Projects are no longer used for delivery work. Existing GitHub Projects stay as read-only history.

## Workspace configuration

These settings are shared by every project. Change them only through an update to the standard.

| Setting | Value |
| --- | --- |
| Teams | Engagements (`ENG`) for client work; Labs (`LAB`) for Nomo Labs' own work |
| Workflow (both teams) | Triage, Backlog, Todo, In Progress, Blocked, Done, Canceled, Duplicate |
| Issue label groups (workspace) | Type, Domain, Needs; plus the ungrouped `Internal` label |
| Project labels (workspace) | One per client, in kebab-case; `nomo-labs` for internal projects |
| Auto-archive (both teams) | Closed issues, after the shortest period Linear offers |
| Auto-close (both teams) | Off |
| Shared views | **Capacity**: all issues in both teams with no status filter; its count is measured against the 230 cap |
| GitHub integration | Connected to the `nomo-consulting` organization, so pull requests link to issues |

## Project initialization checklist

- Check the Capacity view. Confirm the planned issues fit under the 230 cap.
- Create the project in the right team: Engagements for a client engagement, Labs for internal work.
- Name it `<Client> – <Engagement>` for client work, such as `LTH – Website rebuild`, or by outcome for internal work.
- Apply the client project label, creating it on the client's first engagement, or `nomo-labs`.
- Set the lead, start date, and target date once they are confirmed.
- Write the description as a SOW summary: outcome, scope, exclusions, and milestones. Link the repository and the SOW.
- Create only the milestones that apply, using the numbering in the standard. Set a milestone's target date when it is confirmed.
- Plan the project's issues using the required issue content, with Type and Domain on every issue.
- For client projects, record the client's working language and the first report date in the project description.

## Running a project

- Keep issue statuses current, and record blockers as comments on `Blocked` issues.
- Apply a Needs label only while the need is current.
- Label issues that must stay out of client reports with `Internal`.
- Use Linear documents for working material. Move approved decisions into the repository's canonical context.
- For client projects, write a project update before each progress report: every 2 weeks and when each milestone completes.

## Closing a project

- Confirm every issue is `Done`, `Canceled`, or `Duplicate`.
- Export the project's issues to CSV and store the export in the repository's handover or context folder.
- Write a final project update.
- Mark the project completed, so it archives with its issues.

## Migrating existing work

Do not import closed GitHub issues. To move open work into Linear:

- Prepare an item-by-item mapping (title, Type, Domain, status, Needs, milestone) and get it approved.
- Create the issues in the project, with each description linking back to its GitHub issue.
- Reconcile counts, statuses, labels, and milestones.
- Close the GitHub issues with a comment linking to their Linear issues.
