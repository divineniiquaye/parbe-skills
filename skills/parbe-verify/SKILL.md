---
name: parbe-verify
description: Run parbe's checks in the right order (format, lint, typecheck, unit and integration tests, build) and read their output. Use before saying a change works, before committing or opening a pull request, or when CI fails.
---

# Verify a change

## Entry point

Every check is a mise task. CI runs the same tasks through `scripts/ci.sh`.

```sh
mise trust && mise install && mise run install && mise run setup:hooks   # first checkout only
mise run fmt             # write formatting (fmt:backend and fmt:frontend)
mise run check           # check:backend and check:frontend: fmt --check, clippy -D warnings, typecheck, lint, format check
mise run test            # test:backend (needs the local database) and test:frontend
mise run build           # build:backend and build:frontend
```

Start the database for the backend tests with `mise run db:up`, then `mise run migrate:local` once.

## Order

1. `mise run fmt`, so the rest sees formatted code.
2. `mise run check`. Fix every warning. Clippy warnings are errors.
3. `mise run test`. A test that does not run (for example, no database) is a failure to report, not a pass.
4. `mise run build` before a release or a change to configuration, routing or the Dockerfile.

## Reading the output

- `FAIL` in `scripts/ci.sh` prints the last lines of its log, and the log path. Read the first error, not the last.
- A `sqlx` error mentioning `DATABASE_URL must be set` or `database does not exist` is an environment problem.
  Fix the environment and rerun.
- Clippy errors name the lint. Fix the cause; do not add an `#[allow]` without a comment.

## Rules

- Do not disable or weaken a failing test or lint to make a check pass.
- Do not run `deploy:*`, `migrate:production`, `pr:merge` or any `vercel` command. Those belong to the
  orchestrator.
- `mise run test:tooling` runs regression checks on the merge gate and worktree scripts. It stubs `vercel` and
  `gh`, and it refuses to run when a real `vercel` resolves ahead of the stub. Do not work around that refusal.
- In your report, list each check you ran, its result, and any check you could not run with the reason.
