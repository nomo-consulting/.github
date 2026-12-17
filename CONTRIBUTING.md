# Contributing

Thank you for contributing to a Nomo Consulting repository.

## Before creating an issue

- Create issues in Linear, in the project they belong to. GitHub Issues hold only history from before the move to Linear.
- Search the project, including completed issues, for duplicates.
- Strongly prefer an issue that will produce a code, test, context, documentation, or repository update.
- An operational exception is acceptable when it has a concrete outcome, acceptance criteria, an owner, and durable completion evidence.
- Set a Type and a Domain label, and complete every relevant section of the required issue content.
- Never include credentials, secrets, or sensitive client data.

See the [Organization Work Management Standard](docs/work-management-standard.md) for the full policy.

## Working on an issue

- Confirm the outcome, scope, acceptance criteria, and validation before starting.
- Keep the issue's Linear status current.
- When blocked, set the status to `Blocked` and add a comment with the blocker, its owner, and the next action required to unblock it.
- Keep the change focused on the agreed issue boundary.

## Opening a pull request

- Use a draft pull request until the change is ready for review.
- Use the branch name Linear suggests for the issue.
- Link every fully resolved Linear issue with a separate closing reference, such as `Fixes ENG-12`.
- Use `Refs ENG-12` when the pull request supports an issue but does not complete it.
- Include validation evidence, screenshots when applicable, and material risks or rollback steps.
- Update tests, documentation, and canonical context when required.

One pull request may close multiple issues only when the work is inseparable, shares validation and rollback boundaries, and fully satisfies every linked issue.

Repository-specific contribution instructions take precedence when they explicitly override this default.
