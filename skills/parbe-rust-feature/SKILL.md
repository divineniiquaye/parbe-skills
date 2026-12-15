---
name: parbe-rust-feature
description: Add or change a Rust API feature in parbe (a route, a service rule, a repo query, a DTO, a feature error). Use when a task touches backend/crates/parbe/src/features.
---

# Add or change a Rust feature

## Layering (fixed; reviewers check it)

A feature lives in `backend/crates/parbe/src/features/<name>/` with these files:

- `routes.rs`: parse the request and call the service. No business logic, no SQL.
- `service.rs`: authorization, business rules, and every write. It takes an `Actor { user_id, org_id, role }`.
  A write runs in one transaction with one `audit::write` call inside that transaction.
- `repo.rs`: SQL only. Every statement filters by `org_id`, including reads.
- `dto.rs`: request and response types, camelCase on the wire. Requests reject unknown fields.
- `error.rs`: the feature's errors, returned as `ApiError` constructors through `AppError`.
- `mod.rs`: `pub mod`/`mod` lines for the files above, and `pub use routes::router;`.

Then:

1. Add `pub mod <name>;` to `features/mod.rs`, in alphabetical order.
2. Merge the feature's router in `backend/crates/parbe/src/router.rs`.
3. Add the migration first if the feature needs a table (see `parbe-rust-migration`).

## Rules that reviewers check

- Roles come from the membership in the organization named by `X-Org-Id`. Never read a role from a token.
- A service never calls another feature's repo. Shared logic goes in `parbe-domain` or in a service that is
  called through its public function.
- Foreign ids answer `404`, not `403`, so ids from other organizations are not revealed.
- Errors follow `docs/architecture.md` section 6: `VALIDATION_ERROR` (400), `UNAUTHENTICATED` (401),
  `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409), `BUSINESS_RULE` with `details.rule` (422).
- Use `parbe_domain::dates` for dates, and `parbe_domain::pagination` for lists. Add no new date crate.
- Money, if it appears, is an integer in minor units with a currency code. Never a float.
- A secret field is added to `SENSITIVE_KEYS` in `audit.rs` before it can reach `audit_log`. Never log it.
- Comments explain why, not what, as `AGENTS.md` requires. Do not restate the code or narrate the change.

## Checklist

- [ ] Routes parse and delegate; services hold the rules; repos hold SQL.
- [ ] Every write is one transaction with one `audit::write`.
- [ ] Every query filters by `org_id`.
- [ ] Authorization is checked in the service, with a test for each role that must be refused.
- [ ] The route, its status codes and its body match `docs/architecture.md`. If the document is wrong, change
      it in the same pull request.
- [ ] `mise run check:backend` passes.
