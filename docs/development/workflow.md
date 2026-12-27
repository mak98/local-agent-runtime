# Development workflow

Development is issue-driven. Each change should have a clear outcome, reviewable
scope, and verification appropriate to that change.

## Issue hierarchy

Use GitHub issues to track work, with the following conceptual hierarchy:

- **Epic:** a broad runtime outcome.
- **Feature:** a coherent capability within an epic.
- **Story:** an independently valuable outcome, described by an issue with
  acceptance criteria.
- **Task:** a separately trackable piece of work belonging to a story.

Use only the levels needed to make work clear. Link related issues and record
dependencies where they affect sequencing.

## Branch and pull request rules

1. Start each work branch from the latest `main`.
2. Make changes on a branch associated with the issue being addressed.
3. Open a pull request targeting `main`; changes are merged through pull
   requests, not pushed directly to `main`.
4. Every pull request must reference the issue it completes using a GitHub
   closing keyword, for example `Closes #123`.
5. Review and run the relevant checks before merging.

The closing reference should point to the issue whose acceptance criteria the
pull request satisfies. If a pull request only completes a task under a story,
link the task and story clearly, and ensure the story is closed only when its
acceptance criteria are met.

Repository branch protection and automated checks should enforce these rules
where GitHub supports it. Documentation alone does not configure those
settings.

## Issue quality

A story should state:

- The user or operator outcome.
- Context and relevant constraints.
- Acceptance criteria that can be checked.
- Dependencies or documentation impacts, when applicable.

Tasks should describe concrete work and how completion will be verified.

## Documentation and decisions

Update relevant documentation in the same pull request when behavior,
interfaces, policies, or architecture changes. Record significant decisions in
an ADR under [`../decisions/`](../decisions/).

## Checks

Run the checks relevant to the files and behavior changed, and include the
results in the pull request description. The required automated check set will
be established alongside the initial project scaffold.
