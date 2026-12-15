---
name: parbe-frontend-feature
description: Add or change a screen, a server action or server-only data in parbe's Next.js apps (frontend/apps/admin and frontend/apps/web). Use when a task touches a page, a form or a call to the Rust API from the frontend.
---

# Add a frontend feature

## Shape

- `apps/*/app`: routes only. Pages, layouts, `loading.tsx`, `error.tsx`, route handlers. Pages import from
  features and hold no logic.
- `apps/*/features/<name>/`: the logic for one feature. Its `index.ts` is the public surface.
  - `actions.ts`: server actions, starting with `"use server"`. They parse the input with a Zod schema from
    `@parbe/validation`, call the API server-side, and return `{ ok: true, data }` or `{ ok: false, error }`.
  - `components/`: UI built from `@parbe/ui` and `@parbe/brand`.
  - `access.ts` (where useful): pure role checks, so they can be unit tested.
- The browser never calls the Rust API. Only server code does, through the app's `lib/api.ts`, with a token
  obtained on the server.

## Rules

- Forms use react-hook-form with a Zod schema, wired to a server action with `useActionState`.
- Show errors next to their fields, and keep the server's field errors (`details.fields`) visible.
- Every screen that loads data has `loading.tsx` and `error.tsx`, and handles the empty, forbidden and error
  states.
- Use `@parbe/ui` components (`Button`, `Field`, `Select`, `Dialog`, `Table`, `StatusPill`, `EmptyState`)
  rather than hand-rolled controls.
- Do not import `@/` aliases across apps. Use relative imports inside a feature.
- Do not put a secret in a `NEXT_PUBLIC_*` variable or in a client component.
- Hide what a role cannot do, and still refuse it on the server. The server is the check.
- A new route is added to `proxy.ts` only if it needs a session gate.
- Comments explain why, not what, as `AGENTS.md` requires. Do not restate the code or narrate the change.

## Checklist

- [ ] The page is thin, and the logic is in `features/<name>`.
- [ ] Each action returns the `{ ok, data | error }` shape and never throws to the form.
- [ ] Loading, empty, forbidden and error states exist.
- [ ] Each role that is refused gets a test or a server-side check.
- [ ] `mise run check:frontend` and `mise run test:frontend` pass.
