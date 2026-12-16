---
name: parbe-security-review
description: Review a parbe change for authorization, organization isolation, secrets and data exposure, using the project's forbidden list. Use before approving a pull request that touches the API, auth, the audit log, configuration or logging.
---

# Security review

Work through these in order. Each yes-or-no question has a file to check.

## 1. Authorization

- Does every route require a token? (`AuthUser` extractor in `backend/crates/parbe/src/auth`.)
- Does every write call an authorization check in the service layer, not in the route or the UI?
- Is the role taken from the membership, not from a token claim? (`auth/extractor.rs` and `authz.rs`.)
- Does a token for one organization fail in another, and does a non-member get `403`?

## 2. Organization isolation

- Does every SQL statement in a `repo.rs` filter by `org_id`, including reads and updates?
- Does a foreign id answer `404`, and does the response avoid revealing that the id exists elsewhere?
- Do list endpoints filter before they paginate?

## 3. Writes

- Is each write one transaction with one `audit::write` call?
- Does the audit row name the actor and avoid secret values? (`SENSITIVE_KEYS` in `audit.rs`.)
- Are business rules enforced in the service (the last owner, invitation limits), not only in the UI?

## 4. Secrets and configuration

- No secret in a commit, a `.env*` file other than `.env.example`, a test fixture that looks real, or a
  `NEXT_PUBLIC_*` variable.
- `APP_ENV` is read fail-closed (`config.rs`). A new development-only behaviour runs only when `APP_ENV` is
  exactly `development`.
- Tokens are compared in constant time where a shared secret is checked.

## 5. Logging and errors

- No logging of tokens, cookies, query strings, headers or secret values. The access log records route
  templates, never raw paths.
- Error responses use the envelope and generic messages. Stack traces and database errors stay in the server log.
- A new error path maps to a code, not to a raw string from the database.

## 6. Input

- Requests reject unknown fields. Input is validated at the boundary with a stable message.
- Emails are lowercased before comparison and storage.

## 7. Limits, headers and dependencies

- Is a new route expensive, such as an export or a call to a provider? The `/v1` limit counts a request with a
  verified token against its person, and any other request against its client address
  (`backend/crates/api/src/rate_limit.rs`). An organization has its own limit, counted in `Actor` after the
  membership check (`backend/crates/parbe/src/auth/extractor.rs`). An expensive route still needs its own limit or a
  quota.
- A refusal for too many requests answers `429 RATE_LIMITED` with `Retry-After`, through the error envelope.
- A change to `headers()` in an app's `next.config.ts` keeps `X-Frame-Options`, the framing policy,
  `X-Content-Type-Options`, `Referrer-Policy` and HSTS.
- A new dependency is needed, maintained and under an accepted license, and its lockfile change is part of the
  pull request.

## Report

List each finding with the file and line, the risk, and the fix. Say which checks you did not perform.
