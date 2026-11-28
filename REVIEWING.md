# Reviewing a pull request

A review is checking that the change **does what the card asks, works, and is safe**, not just reading the diff. Aim to review within **one working day** of being asked.

## 1. Understand it (5 min)

- Read the Planner card and the PR description. What should be different after this merges?
- **Is the base branch `t3-keystone`** in `ontrack-features-t3-2026`? If not, stop and tell the author.
- Does it span api *and* web? Then find the linked PR and review them together.

If you can't tell what the PR is for, ask the author to improve the description before going further.

## 2. Read the changes

Look for:
- [ ] Only files related to the card changed. No unrelated formatting or stray files.
- [ ] Names make sense. Tricky logic has a short comment.
- [ ] No leftover `console.log`, `puts`, `debugger`, commented-out code or TODOs without a card.
- [ ] Errors, empty lists, loading and "no permission" cases are handled.
- [ ] Tests were added or updated for the new behaviour.
- [ ] Database migrations are reversible and don't damage existing data.
- [ ] Docs are updated if behaviour or setup changed.

## 3. Run it

Check the PR out locally. Replace `42` with the PR number, and run it in the matching repo:

```bash
git fetch origin pull/42/head:review/pr-42
git switch review/pr-42
```

For an api + web pair, check out both PRs (one in each repo). Then:
- run migrations if the PR adds any (`bundle exec rails db:migrate`);
- wait for the web app to rebuild;
- run the tests for the changed files;
- **use the feature** as the roles it affects, e.g. `student_1` and `atutor`.

When you're done, go back to the team branch: `git switch t3-keystone`.

## 4. Security and privacy check

- [ ] New endpoints check the user is signed in **and** allowed to see this data.
- [ ] There's a test showing another user is refused.
- [ ] No secrets, tokens or real student data anywhere: code, tests, screenshots.
- [ ] Nothing new is logged that shouldn't be (passwords, tokens, personal data).
- [ ] Peer progress: no peer identities, no exact counts, and small classes still hidden.

## 5. Leave the review

On GitHub: **Files changed → Review changes**.

| Choose | When |
|---|---|
| **Approve** | It works, it's safe, and any remaining comments are small suggestions. |
| **Request changes** | Something is broken, unsafe, untested or doesn't match the card. |
| **Comment** | You have questions but haven't finished reviewing. |

Write a short summary:

```
Tested as student_1 and atutor on t3-keystone + this branch.
✅ Unit summary shows for a 25-student unit, hidden for 10
✅ Tests pass, build passes
❗ The endpoint accepts target_grade from the query string — should come from the project (see comment)
```

Be kind and specific: point to the line, say why, and suggest a fix where you can. Review the code, not the person.
