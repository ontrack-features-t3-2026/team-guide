## What and why

<!-- One or two sentences: what changes for the user, and why. -->

**Planner card:** <!-- link or title -->
**Linked PR (other repo):** <!-- api ↔ web, or "none" -->

## How I tested it

<!-- Commands you ran and what you clicked through, as which user. -->

- [ ] Tests for changed/new code pass
- [ ] Lint passes (`rubocop` / `npm run lint`)
- [ ] Web only: `npm run build` passes
- [ ] Tried it in the browser as: <!-- student_1 / atutor / aconvenor / aadmin -->

## Screenshots

<!-- Before / after for anything visual. Synthetic data only. -->

## Security and privacy

<!-- Does this touch login, permissions, student data, notifications, uploads or secrets? If yes, how is it protected? If no, write "No impact". -->

## Checklist

- [ ] Base branch is **`t3-keystone`** in `ontrack-features-t3-2026`
- [ ] One card, one focused change. No unrelated files.
- [ ] No passwords, tokens, keys, `.env` files or real student data
- [ ] New endpoints have an authorisation check **and** a test for it
- [ ] Migrations (if any) are reversible
- [ ] Docs updated if behaviour or setup changed
