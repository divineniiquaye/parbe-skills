---
name: parbe-rust-tests
description: Write or run parbe's Rust tests (backend/crates/parbe/tests and backend/crates/api/tests), including the negative authorization cases every write needs. Use when adding a route or rule, or when a test fails.
---

# Write Rust tests

## Layout

- `backend/crates/parbe/tests/<feature>.rs`: one file per feature, with `#[sqlx::test]` integration tests.
- `backend/crates/parbe/tests/common/mod.rs`: shared helpers. It is the first place to look.
- `backend/crates/api/tests/`: tests of the HTTP pipeline (envelope, health, request log).
- Unit tests sit beside the code in `#[cfg(test)] mod tests`.

## Helpers in `common`

- `TestKeys::new()`: an Ed25519 key pair. `jwks()` gives the JWKS for the verifier.
- `token_for(&keys, sub, email, name)`: a valid access token. `unverified_token_for` and
  `token_without_verified_claim` cover the email-verification cases.
- `insert_user`, `insert_org`, `insert_other_org`, `add_member(pool, org, user, role)`, `verify_email`.
- `state_with_db(pool, &keys)`, `app(state)`, and `send(&app, method, path, token, org, body)`.

## What every write needs

Each write test covers:

1. The happy path, with the expected status and body.
2. No token: `401` with the envelope.
3. A signed-in non-member of the organization: `403`.
4. A member without the role the action needs: `403`.
5. A foreign id from another organization: `404`.
6. Each business rule and each conflict, with its status and `details.rule` or code.
7. The audit row: one row with the right action, entity and actor, and no secret in `changes`.

A role claim in the token must not change the outcome. Keep a test that proves it.

## Running

```sh
mise run test:backend                                  # everything, against the local database
cd backend && DATABASE_URL=postgres://postgres:postgres@localhost:5433/parbe \
  cargo test -p parbe --test orgs                      # one file
```

DB tests fail rather than skip when the database is unreachable. That is deliberate.

## Rules

- Do not disable a failing test or weaken an assertion to make it pass. Fix the code or record why the
  assertion was wrong.
- Do not add `#[allow(clippy::…)]` without a comment that explains it. Test helpers that unwrap say so at the top of the file.
- Test names state the behaviour: `a_non_member_gets_403_for_an_org`.
