---
name: commit
description: Write and make a commit in the OnTrack repos (doubtfire-api, doubtfire-web, doubtfire-deploy) following the Features team's rules. Use whenever you are about to run `git commit`, or the user asks you to commit, split changes into commits, or write a commit message.
---

# Committing in OnTrack

A commit is one logical change with a message a reviewer can trust without opening the diff.

## 1. Check where you are

Run these in the repo you changed (`doubtfire-api`, `doubtfire-web` or `doubtfire-deploy`, never the parent folder):

```bash
git branch --show-current
git status --short
```

- If the branch is `11.1.x`, `t2-reference`, `11.0.x` or `main`, **stop**. Tell the user to make a branch from `origin/11.1.x` first, named `<type>/<short-description>` with a type from the team guide's CONTRIBUTING.md (`feature/`, `fix/`, `enhance/`, `looks/`, `quality/`, `test/`, `doc/`, `config/`, `speed/`).
- If the change spans api and web, make a commit in each repo. Never commit the submodule pointer in `doubtfire-deploy` unless the user asks.

## 2. Choose what goes in

Read the whole diff before staging: `git diff` and `git diff --staged`.

- **One change per commit.** A refactor, a feature and a formatting sweep are three commits. If the message needs "and", split it.
- Stage by path or hunk (`git add <file>`, `git add -p`). Never `git add -A` or `git add .` without reading the list it would add.
- **Never stage:** `.env*`, credentials, keys or tokens, `tmp/`, `log/`, `node_modules/`, `coverage/`, `*.pid`, database dumps, real student names, marks or feedback. If one is already staged, unstage it and tell the user.
- Leave out debug output (`console.log`, `puts`, `binding.pry`, `debugger`, `[DEBUG-…]` logs) and commented-out code.
- Code changes ship with their test changes in the same commit.

## 3. Write the message

Format (Conventional Commits; `doubtfire-web` enforces it with commitlint on commit):

```
<type>(<area>): <what changes, imperative, lower case, no full stop>

<body: why, wrapped at 100 characters, optional for small changes>

<footer: Refs/Closes, optional>
```

**Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `style` (formatting only), `chore`, `build`, `ci`, `revert`.

**Area:** the feature or part, in the team's words: `ppi`, `notifications`, `unit-hub`, `calendar`, `submissions`, `theme`, `a11y`, `dashboard`, `api`, `web`, `deps`, `ci`. Use the existing words in `git log --oneline -20` before inventing a new one.

**Subject line rules:**
- Imperative: "add", "fix", "remove", not "added", "adds" or "adding".
- Says what changes for the code or the user, not what you did: `fix(ppi): hide figures below the minimum cohort size`, not `fix(ppi): updated service`.
- 72 characters or fewer, so it doesn't wrap on GitHub.
- No full stop, no emoji, no capital after the colon.

**Body:** only when the subject can't carry the reason. Explain *why* the change was needed and anything non-obvious (a constraint, a rejected approach, a behaviour change). Don't list the files, don't restate the diff.

**Footer:** `Refs: <Planner card title or link>` when there is one. `BREAKING CHANGE: <what breaks>` for API or database changes others must react to.

**Never add** `Co-Authored-By` lines for an AI, "Generated with…", or any other AI attribution. The commit's author is the person who runs it, and they are responsible for it.

### Good and bad

```
feat(ppi): add unit summary endpoint for staff

Staff could only see peer progress per task. The summary groups
snapshots by target grade and applies the same cohort floor and
10% bucketing as the task endpoint.

Refs: F-24 live PPI unit summary
```

| Bad | Why | Better |
|---|---|---|
| `fix: bug fix` | Says nothing | `fix(calendar): use the unit's time zone in iCal feeds` |
| `feat(ppi): Added new endpoint.` | Past tense, capital, full stop | `feat(ppi): add unit summary endpoint` |
| `chore: update files` | No type fits "update files"; split by what really changed | separate `refactor(…)` and `test(…)` commits |
| `feat(web): add toggle and fix dark mode and tidy imports` | Three changes | three commits |
| `fix(ppi): comprehensive overhaul to enhance robustness` | Filler words | name the actual fix |

## 4. Commit and check

Write the message to a file or use `-m` once per paragraph, then:

```bash
git commit
git log -1 --stat
```

If the commitlint hook rejects the message, fix the message. Don't bypass hooks with `--no-verify` or `core.hooksPath`. If the hook itself can't run on the host, commit from a terminal inside the dev container.

Don't push, amend a pushed commit, or force-push unless the user asks. Don't commit to protected branches. Tell the user the commit hash and subject when you're done.
