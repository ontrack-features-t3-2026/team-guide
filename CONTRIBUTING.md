# How we work

From a task on the Planner board to merged code.

```
Planner card (assigned to you)
   ↓
your own branch, made from 11.1.x
   ↓
small commits + tests
   ↓
PR into 11.1.x  →  1 teammate approves  →  team lead merges
   ↓
when a whole feature is done: lead opens a PR to thoth-tech from your branch
```

## The rules

1. **One Planner card = one branch = one PR.** If a card is too big for a PR someone can review in about 30 minutes, ask the lead to split it.
2. **Never commit to `11.1.x` directly.** It's protected, so pushes are rejected anyway.
3. **Never merge your own PR.** One teammate approves, then the lead merges.
4. **Never open PRs to `thoth-tech` or `doubtfire-lms` yourself.** The lead sends finished features upstream.
5. **No secrets, no real student data.** No passwords, tokens or `.env` files in commits; synthetic data only in tests and screenshots. See [the security rules](#security-and-privacy).

## 1. Pick up a card

- Assign the Planner card to yourself and move it to **In progress**.
- Before coding, read the card and write down:
  - what "done" looks like;
  - which repo(s) it touches (api, web, or both).
- Ask in the team chat if anything's unclear. A question now saves a rewrite later.

## 2. Make a branch

Always start from the **latest** `11.1.x`. Run this inside the repo you're changing (`doubtfire-api` or `doubtfire-web`):

```bash
git fetch origin
git switch -c feature/ppi-unit-summary origin/11.1.x
```

**Branch names:** `<type>/<short-description>`, lowercase with hyphens.

| Type | Use for |
|---|---|
| `feature/` | New behaviour |
| `fix/` | Bug fix |
| `enhance/` | Improving something that already works |
| `looks/` | Visual or UI-only change |
| `quality/` | Refactor, cleanup, no behaviour change |
| `test/` | Tests only |
| `doc/` | Documentation |
| `config/` | Config, CI, Docker |
| `speed/` | Performance |

**Changing both api and web?** Use the **same branch name in both repos**, and open two PRs that link to each other.

## 3. Commit

Make small commits that each do one thing. Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<area>): <what changed, in present tense>
```

```
feat(ppi): add unit summary endpoint
fix(web): show empty state when cohort is too small
test(ppi): cover small-cohort suppression
docs(ppi): explain the unit summary privacy rules
```

Types: `feat`, `fix`, `docs`, `test`, `refactor`, `style`, `chore`, `perf`.

Commit often and push at least daily, so your work is backed up and visible:

```bash
git add <files you changed>        # not "git add ." — check git status first
git commit -m "feat(ppi): add unit summary endpoint"
git push -u origin feature/ppi-unit-summary
```

## 4. Test before you open a PR

Run these in a VS Code terminal inside the container.

| Repo | Run | Must pass |
|---|---|---|
| API | `bundle exec rails test test/<the files you touched or added>` | Yes |
| API | `bundle exec rubocop <changed .rb files>` | Yes |
| Web | `npm run lint` | Yes |
| Web | `npm run test:ci` | Yes |
| Web | `npm run build` | Yes (catches errors the dev server ignores) |

Then **click through it yourself** as the right role (student, tutor, convenor).

New code needs tests:
- **API:** a test for every new endpoint, *including one proving a user without access gets refused*.
- **Web:** a spec for every new component or service.

## 5. Open the PR

1. On GitHub, click **Compare & pull request** on your branch.
2. **Check the base branch is `11.1.x`** in `ontrack-features-t3-2026`, **not** `thoth-tech` and not `11.0.x`. GitHub sometimes defaults to the parent repo, so check every time.
3. Fill in the [PR template](templates/pull_request_template.md): what, why, how you tested, screenshots, and the link to the Planner card.
4. Not finished yet but want early feedback? Open it as a **Draft**.
5. Ask for a review in the team chat, and move the Planner card to **In review**.

## 6. Review and merge

- A teammate reviews using [REVIEWING.md](REVIEWING.md).
- Fix the comments by pushing more commits to the same branch; the PR updates itself.
- Reply to each comment, even if just "Fixed in abc123".
- Once approved, the lead merges.
- Move the Planner card to **Done**.
- **Don't delete your branch,** even though GitHub offers a button. The lead sends the feature to thoth-tech from it, then deletes it ([BRANCHES.md](BRANCHES.md#sending-work-upstream-to-thoth-tech)).
- Start your next card from a fresh `11.1.x`.

## Keeping your branch up to date

If `11.1.x` moved on while you were working:

```bash
git fetch origin
git merge origin/11.1.x       # fix any conflicts, then commit
git push
```

Use merge, not rebase, on branches that already have a PR, so reviewers' comments stay attached.

## Security and privacy

- Never commit passwords, API keys, tokens, private keys or `.env` files. The test values in `devcontainer.env` are only for local use.
- Use synthetic data only. No real student names, IDs, marks, feedback or calendar links in code, tests, screenshots or PR text.
- Every new endpoint checks **who** is asking and **whether they're allowed**, and has a test for it.
- Peer-progress numbers stay anonymous and rounded. Never show who the peers are or exact counts.
- Demo or mock data must never show in a production build.

## Keeping evidence (for your own portfolio)

You'll need to show what *you* did. Keep links to:
- your Planner cards;
- your PRs, including review comments you gave and received;
- before and after screenshots;
- test results.

Your merged PRs are the strongest evidence.
