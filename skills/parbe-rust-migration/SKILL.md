---
name: parbe-rust-migration
description: Add a database migration to parbe's Postgres schema (backend/crates/parbe/migrations). Use when a task needs a new table, column, index or constraint in the app schema.
---

# Add a migration

## Rules

- Migrations are append-only once committed. Never edit a committed file. Add a new one.
- Pick the next number from the directory, not from memory. The current files are `0001_init.sql`,
  `0002_identity_orgs.sql` and `0003_audit_log.sql`.
- Everything lives in the `app` schema. Rust never writes to `public`, which Better Auth owns.
- Apply locally with `mise run migrate:local`. The `migrate` binary uses `DATABASE_URL_UNPOOLED`, falling back
  to `DATABASE_URL`. The API never runs migrations on startup.
- Migrations run as a separate step before a deploy. Production migrations are `mise run migrate:production`,
  for the orchestrator only.

## Style, from the existing files

- Open with a short header: what the file adds and any rule it relies on.
- Every organization-scoped table has `org_id uuid NOT NULL REFERENCES app.organizations(id) ON DELETE CASCADE`
  and an index that starts with `org_id`.
- Use `created_at` and `updated_at timestamptz NOT NULL DEFAULT now()`, and attach the
  `app.set_updated_at()` trigger from `0001_init.sql`.
- Use enums for closed sets (`app.member_role` style), declared in the migration that needs them.
- Use partial unique indexes for "one live row" rules, such as `invitations_pending_key`.
- Use `CHECK` constraints for shape (lowercase emails, three-letter currency codes).
- Store emails lowercased, and let the constraint enforce it.
- Group long enum lists with SQL comments.

## Checklist

- [ ] The file is the next number, and no committed file changed.
- [ ] Every new org-scoped table has `org_id`, its foreign key and an index.
- [ ] Constraints that the code relies on exist in SQL, not only in the service.
- [ ] A test in `backend/crates/parbe/tests/migrations.rs` asserts each new constraint by SQLSTATE.
- [ ] `mise run test:backend` passes against a local database.
