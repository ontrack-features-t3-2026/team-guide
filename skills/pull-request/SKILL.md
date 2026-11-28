---
name: pull-request
description: Write the description for a pull request into the Features team's t3-keystone branch, using the team PR template. Use when the user asks to open a PR, write or improve a PR description, or get a branch ready for review.
---

# Pull request descriptions for OnTrack

A PR description lets a teammate review in about 30 minutes: what changed, proof it works, and what could break. Keep prose short. Every sentence must be specific to this PR.

## Before writing

1. Check the base: PRs go to **`t3-keystone`** in `ontrack-features-t3-2026`, never to `thoth-tech` or `doubtfire-lms`. If the user asks for an upstream PR, stop and tell them the team lead does that.
2. Read what's actually in the branch, not what you remember doing:
   ```bash
   git fetch origin
   git log --oneline origin/t3-keystone..HEAD
   git diff --stat origin/t3-keystone...HEAD
   git diff origin/t3-keystone...HEAD
   ```
3. If the diff includes unrelated files (formatting sweeps, lockfile churn, stray debug code), tell the user before writing the description. The fix is a smaller branch, not a longer description.
4. If a matching branch exists in the other repo (api ↔ web), note it for "Linked PR".

## Fill the template

Use the team template (`templates/pull_request_template.md` in the team guide). Fill every section; delete the HTML comments. Write "None" or "No impact" rather than leaving a section empty.

### What and why

One or two sentences on what changes for students, tutors or convenors, and why. Use OnTrack's words (unit, project, task definition, target grade; see the team guide's `GLOSSARY.md`).

Then add **one** small visual if it makes the change clearer, the smallest that makes the point:

- a call tree for new control flow,
- a component tree for UI structure,
- a short file tree for new or moved files,
- a `diff` of the shape that changed,
- a Mermaid sequence diagram when api and web talk to each other.

```diff
 ProjectDashboard
   <task-list>
+  <peer-progress-summary>   # hidden below the cohort floor
```

Skip the visual for a one-line fix.

### How I tested it

Concrete evidence, best first:

1. **Screenshots** before and after, for anything visual, light and dark mode if the theme is involved. Synthetic data only.
2. **Test output**: the test names that now pass, and the command used.
3. **Manual steps**: what you clicked, signed in as which user (`student_1`, `atutor`, `aconvenor`, `aadmin`).

Only tick a checklist box for something that was actually run in this branch. Don't claim lint, build or tests passed without the output. If something wasn't tested, say so.

### Security and privacy

Say plainly whether the change touches sign-in, permissions, student data, notifications, uploads or secrets. If it does, say how access is checked and which test covers it. New endpoints need an authorisation check and a test for it. For peer progress, confirm the cohort floor and bucketing still apply.

### Risk

Add a short line at the end of "What and why" when it applies:

- **Hard to undo:** migrations that drop or rewrite data, renamed API fields that the other repo depends on, changed URLs.
- **Wide reach:** shared components, global styles, authentication, background jobs.

If neither applies, leave it out.

## Title

Same format as a commit subject: `feat(ppi): add unit summary endpoint for staff`. 72 characters or fewer.

## Don't

- Don't open the PR or push unless the user asks. Give them the title and body to paste, or use `gh pr create --base t3-keystone` only when they say to.
- No "This PR introduces a comprehensive…", no lists of every file, no restating the commits one by one, no emoji.
- No AI attribution lines ("Generated with…", co-author trailers).
- No real student data in descriptions or screenshots.
