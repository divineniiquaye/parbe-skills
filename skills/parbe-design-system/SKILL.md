---
name: parbe-design-system
description: Apply parbe's design tokens, components and accessibility rules when a change touches UI. Use for any visual change, new component, colour, font or spacing decision.
---

# Design system

## Required reading

- `DESIGN.md` at the root of the parbe repository: the design reference (colour roles, contrast ratios, type
  scale, layout, components, accessibility and the UI checklist). Read it before any visual change. This skill
  summarises it; where they differ, `DESIGN.md` wins and this skill needs an update.

## Source of truth

- `frontend/packages/brand/src/tokens.css` and `base.css`: colour, type and spacing as CSS variables.
- `frontend/packages/brand/src/palette.ts`: the same colours as values, for server-rendered images.
- `frontend/packages/ui`: the components. Read the component before writing a new one.

## Hard rules

- Use the tokens. No hex literals, no pixel colours and no one-off font sizes in app code.
- Use `@parbe/ui` components before writing a new control.
- Status is never conveyed by colour alone. Pills and badges carry text.
- Text meets the contrast ratios in `DESIGN.md`, section 2. Never put `paper` text on `terracotta`; use `ink`.
- Parbe is light-only. Do not add a dark theme without a `DESIGN.md` change.
- Every interactive target is at least 44 px square on touch layouts.
- Focus is visible. Keyboard users reach every control in a logical order.
- Motion respects `prefers-reduced-motion`.

## Checks before a UI change is done

- Look at the change at a narrow width (360 px) and a wide width (1440 px). No horizontal scroll at either.
- Tab through the new controls. Each has a visible focus ring and a name.
- Put the two widths in the pull request description, with the screens they were checked on.
- Run `mise run check:frontend` and `mise run test:frontend`. The UI package has unit tests for its layout helpers.

## Changing the look

A restyle changes tokens in `tokens.css`, not every component. If a component needs a colour that no token
provides, add a token first, then use it.
