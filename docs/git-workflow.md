# NorthStar Git Workflow

## Branching strategy

- `main`: always stable and deployable.
- `feature/*`: active development branches.
- `bugfix/*`: fixes that require a branch separate from feature work.
- `release/*`: optional stabilization branches when needed.

### Example feature branches
- `feature/habit-tracker`
- `feature/journal`
- `feature/expense-management`

## Commit convention

Use simple, tracking-aware commit messages:
- `NS-15 Create habit screen`
- `NS-20 Add SQLite repository`

Prefer clear messages that connect code changes to Jira stories or backlog items.

## Pull request workflow

1. Create a Jira story.
2. Create a feature branch from `main`.
3. Implement changes and commit frequently.
4. Push the branch to the remote repository.
5. Open a pull request.
6. Request review and address feedback.
7. Merge using Squash and Merge.

## Best practices

- Keep changes focused to a single feature or fix.
- Rebase or merge from `main` before opening a PR.
- Use descriptive PR titles and summaries.
- Link PRs to Jira stories when available.
- Run tests and verify the app on a physical device before merge.
