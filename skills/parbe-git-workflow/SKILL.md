---
name: parbe-git-workflow
description: Commit messages, lanes, branches, pull requests and review verdicts for parbe. Use when committing, creating a branch or worktree, opening a pull request, or answering review.
---

# Git workflow

## Lanes

Work happens on a branch in its own worktree:

```sh
mise run wt:new <type>/<scope>-<slug>   # from origin/main, in a sibling ../parbe-<scope>-<slug>
mise run wt:rm <branch>                  # after the merge; refuses unpushed commits
```

Types: `feat`, `fix`, `chore`, `docs`, `ci`, `test`, `refactor`, `build`, `perf`, `style`.
Scopes: `web`, `admin`, `ui`, `brand`, `validation`, `api`, `backend`, `db`, `auth`, `infra`, `docs`, `deps`, `ci`.
These match `frontend/commitlint.config.mjs`.

## Commits

- Conventional Commits: `type(scope): summary`, imperative, lowercase, under 100 characters.
- Stage explicit paths: `git add <path> && git commit -m "…"`. Avoid `git add -A`, `git add .` and `git commit -a`,
  which can pick up `.env` files or build output.
- Every commit passes commitlint and the pre-commit hook. Do not use `--no-verify`.
- Never commit a secret, a `.env*` file other than `.env.example`, `target/`, `node_modules/` or `.vercel/`.

## Pull requests

- Open the pull request as a draft while it is not ready. Mark it ready when local checks pass.
- The title is a Conventional Commit. The description fills in the template in `.github/pull_request_template.md`.
- Record the CI run that concluded success on the head commit.
- Keep one concern per pull request.

## Review

- Answer each review comment in a new commit, so the reviewer can see what changed.
- Do not merge your own pull request. The orchestrator merges with `PARBE_ORCHESTRATOR=1 scripts/merge.sh <n>`
  (or `mise run pr:merge -- <n>`), after the gate passes.

## Never

- Push to `main`. The pre-push hook refuses it unless `PARBE_ORCHESTRATOR=1`, which only the orchestrator sets.
- Rewrite published history on a shared branch.
- Skip hooks or CI.
