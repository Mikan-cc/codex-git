# Repository Workflow

These rules apply to the entire repository.

## Before editing

- Run `git status --short --branch` and inspect relevant diffs.
- Treat existing uncommitted changes as user work. Do not overwrite, revert, or
  delete them unless the user explicitly asks.
- Keep each change scoped to the requested task.

## Verification and commits

- Run the most relevant tests, lint, or build checks for the change.
- Before committing, inspect the diff and stage only files related to the task.
- Use Conventional Commit messages such as `feat:`, `fix:`, `docs:`, `test:`,
  `refactor:`, or `chore:`.
- Commit after completing a coherent, verified task so it can be undone easily.
- Do not push unless the user explicitly asks to push.
- If verification cannot be run, report that clearly instead of claiming it
  passed.

## Undo requests

- Interpret "undo the last step" as undoing the assistant's most recent task,
  not an unrelated user change.
- For uncommitted changes, restore only the files affected by that task.
- For a committed change, prefer `git revert` when history has been shared.
- Verify the restored state and report any remaining changes.

## Safety

- Never run `git reset --hard`, `git checkout -- .`, or `git clean` on user work
  without explicit confirmation.
- Never force-push or rewrite shared history without explicit confirmation.
- Do not modify Git configuration, hooks, or remotes unless requested.
