---
name: parbe-codebase-map
description: Find where code, rules and CI live in the parbe codebase, and the read order before changing anything. Use at the start of a task, or when unsure which folder or rule applies.
---

# Map the codebase

Read the rules before the code. Do not read the whole repository: read the paths your task names and the
documents below.

## Read order

1. `AGENTS.md`: layering, organization scope, forbidden actions, Definition of Done.
2. `docs/architecture.md`: tenancy, roles, the request pipeline, the error envelope and the audit log.
3. `DESIGN.md`: the design reference. Required reading before any change that affects the interface.
4. `docs/operations.md`: setup, environment variables, migrations, CI, deployment.
5. `CONTRIBUTING.md`: lanes, commits, pull requests and the merge gate.

## Where things are

| Path | What it holds |
|---|---|
| `backend/crates/api` | The `parbe-api` binary: the `/v1` router, request ids, access log, panic handling, CORS, the `/v1` rate limit per person and per client address (`rate_limit.rs`), its settings and `/health`. |
| `backend/crates/domain` | `parbe-domain`: the error envelope, pagination, validation helpers. No I/O. |
| `backend/crates/parbe` | The application: `auth/` (token verification and the `Actor`), `authz.rs`, `audit.rs`, `config.rs`, `db.rs`, `rate_limit.rs` (the counters, and the organization limit), `features/*`, `migrations/`, and the `migrate` and `seed` binaries. |
| `backend/crates/parbe/tests` | Integration tests, one file per feature, with shared helpers in `common/`. |
| `frontend/apps/admin` | The workspace app: onboarding, dashboard, team, audit log, settings, sign-in. |
| `frontend/apps/web` | The public site and the account pages. |
| `frontend/packages/auth` | The Better Auth configuration both apps share. |
| `frontend/packages/ui` | Accessible components. |
| `frontend/packages/brand` | Logo, palette and design tokens (`tokens.css`, `base.css`). |
| `frontend/packages/validation` | Zod schemas and the error text shared by forms and the API. |
| `DESIGN.md` | The design reference: colour, type, layout, components and accessibility. Read before any visual change. |
| `mise.toml` | Every task. Start here for any command. |
| `scripts/` | `ci.sh` (the CI runner), `guard.sh` (loopback database guard, orchestrator guard), `merge.sh`, `worktree.sh`. |
| `.github/workflows` | `ci.yml` calls `frontend.yml` and `backend.yml`, which run `scripts/ci.sh`. |

## Routes in the Rust feature set

The API nests `parbe::router()` under `/v1`. Handlers are mounted without the prefix:

- `/me` (GET), `/onboarding` (POST): the signed-in person.
- `/org` (GET, PATCH), `/org/members` (GET), `/org/members/{member_id}` (PATCH, DELETE).
- `/org/invitations` (GET, POST), `/org/invitations/{invitation_id}` (DELETE).
- `/audit` (GET).

## Rules to remember

- The rules in `AGENTS.md` win over anything in this skill set. If they disagree, say so and follow them.
- Migrations and the schema are in `backend/crates/parbe/migrations`. The `app` schema belongs to Rust; `public` belongs to Better Auth.
