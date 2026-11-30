# Porting T2 code with cherry-pick

How to copy one T2 PR from `t2-reference` onto `11.1.x`. Read [FEATURE-REVIEW.md](FEATURE-REVIEW.md) first for how to decide what's worth porting.

## How it works

`t2-reference` has every T2 PR as one merge commit, named `review: merge PR #<number>`. A cherry-pick copies just the changes from one commit onto the branch you're on. You get that PR and nothing else: none of the other T2 PRs, and none of the old 11.0.x code underneath.

The commit for each PR, and how many files conflict, is in the **T2 code to port** table in the backlog.

## Before you start

Do this once:

```bash
git config --global rerere.enabled true
```

With this on, git remembers how you fixed a conflict. If the same conflict comes back (say you abort and try again), it fixes it for you.

Run everything below in the repo you're porting into: `doubtfire-deploy/doubtfire-api` or `doubtfire-deploy/doubtfire-web`, on your machine, not inside the container.

## 1. Look at the commit

```bash
git fetch origin
git show --stat -m --first-parent 0bc75318        # files the PR changed
git diff 0bc75318^1 0bc75318 -- app/api/           # the changes, one folder at a time
```

`0bc75318` is PPI (API #126). Swap in your own commit.

## 2. Make a branch from 11.1.x

```bash
git switch -c feature/port-ppi origin/11.1.x
```

One branch per T2 PR, named `feature/port-<feature>` (or `fix/...` for #120, #121, #535, #543).

## 3. Cherry-pick it

```bash
git cherry-pick -x -m 1 0bc75318
```

- `-m 1` means "the changes this PR made". A merge commit has two parents, and parent 1 is `t2-reference` from just before the PR went in.
- `-x` adds `(cherry picked from commit 0bc75318…)` to the commit message, so it records where the code came from.

If there are no conflicts, you're done with this step. Go to step 5.

### API PRs that change the database

**Don't keep T2's migrations.** We write every database change fresh on `11.1.x`, so there's one clean schema (unit 0 in the backlog). For an API PR with files in `db/`, cherry-pick without committing, then put `db/` back to how `11.1.x` has it:

```bash
git cherry-pick -x -m 1 --no-commit 0bc75318
git restore --source=origin/11.1.x --staged --worktree db/
```

That removes T2's migration files and `schema.rb` changes, and keeps the rest of the PR. Then write the migration yourself, inside the container:

```bash
cd /workspace/doubtfire-api
bundle exec rails generate migration CreatePeerProgressSnapshots
```

Read T2's version for what's needed (`git show 0bc75318:db/migrate/<file>`), but write it to fit `11.1.x`:

- Check unit 0's table first. Some T2 tables and columns are dropped or replaced by doubtfire-lms's.
- Use the names and types doubtfire-lms uses for the same kind of thing.
- One migration per feature is fine. You don't need T2's chain of fix-up migrations.

Then run `bundle exec rails db:migrate`. That updates `db/schema.rb`, which you commit along with the migration. Finish with `git commit`. Check the message names the T2 commit, and if it doesn't, add the source line yourself, as in the part-commit example below.

## 4. Fix the conflicts

```bash
git status            # "both modified" = a conflict
```

Open each conflicted file. Git marks the clash:

```
<<<<<<< HEAD
what 11.1.x has now
=======
what T2's PR wanted
>>>>>>> 0bc75318
```

Edit it to what it should be, delete the markers, then `git add <file>`. The rules:

- **Not part of your feature:** keep the 11.1.x side. doubtfire-lms has moved on, and T2's copy is older.
- **Part of your feature:** keep T2's side, but check it still fits the code around it.
- **Both changed the same logic:** combine them by hand. If you can't tell what's right, ask in the team chat.

Some files you don't merge by hand. Take the 11.1.x version, then regenerate:

| File | Do this |
|---|---|
| `db/schema.rb`, `db/migrate/` | Don't merge them. Put `db/` back to 11.1.x and write the migration fresh (see "API PRs that change the database" above) |
| `package-lock.json` | `git checkout --ours package-lock.json`, then run `npm install` inside the container |
| `Gemfile.lock` | `git checkout --ours Gemfile.lock`, then run `bundle install` inside the container |

(During a cherry-pick, `--ours` is your branch, which is 11.1.x.)

When every file is added:

```bash
git cherry-pick --continue
```

**To give up and go back:** `git cherry-pick --abort`. Nothing is lost, and you can try again.

### Too many conflicts?

Stop if any of these is true:

- you can't tell what the right answer is for several files
- the conflicts are mostly in code outside your feature
- T2's version and doubtfire-lms's version do the same job in different ways

Abort, then write in your unit's issue which files clash and why. We'll decide together whether to port, rebuild, or drop it.

## 5. Fix what's missing

A PR that goes in cleanly can still fail to build. It may use something an earlier T2 PR added. Find where a missing name came from:

```bash
git log origin/t2-reference -S 'PeerProgressService' --oneline
```

Check `11.1.x` first: doubtfire-lms may already have it, or something newer that does the same job. If not, copy in only the piece you need, even when it comes from the platform PRs (API #119, web #534), and say so in your PR. A missing gem or npm package goes in your PR too: add it to `Gemfile` or `package.json` and run `bundle install` or `npm install` inside the container.

## 6. Run it and test it

Follow steps 2 and 3 of [FEATURE-REVIEW.md](FEATURE-REVIEW.md) on your branch: run migrations, run your area's tests, and use the feature as every role it affects.

Removing parts you decided not to keep? Do it in a separate commit after the cherry-pick, e.g. `refactor(ppi): drop demo data from dashboard`. It keeps clear what was T2's and what we changed.

## 7. Open the PR

```bash
git push -u origin feature/port-ppi
```

Open a PR into **`11.1.x`** on `ontrack-features-t3-2026` (not thoth-tech, not doubtfire-lms). In the description add:

```
Ported from thoth-tech/doubtfire-api#126 (t2-reference 0bc75318).
Left out: <what you dropped and why>
Conflicts: <files you resolved, and how>
```

## Copying only part of a commit

Use this for the huge PRs (web #537, #545) and for T2's final changes (`bd8e372a` api, `179b22c21` web). Those mix several features, so take only your unit's files.

```bash
git switch -c feature/port-course-flow origin/11.1.x
git checkout bfaf8a4cb -- src/app/courseflow src/app/api/services/course-flow.service.ts src/app/api/models/course-flow.ts
```

This copies those files as T2 had them. Never copy `db/` this way: write migrations fresh. For a file that already exists on 11.1.x, apply only T2's changes instead of overwriting it:

```bash
git diff 179b22c21^1 179b22c21 -- src/app/common/notifications-page | git apply -3
```

`-3` leaves conflict markers where it can't apply, the same as a cherry-pick.

`-x` doesn't apply here, so write the source in the commit message yourself:

```
feat(course-flow): port Course Flow from T2

Ported from thoth-tech/doubtfire-web#537 (t2-reference bfaf8a4cb),
src/app/courseflow and the course-flow service and model only.
```

## Quick reference

```bash
git fetch origin
git switch -c feature/port-<name> origin/11.1.x
git cherry-pick -x -m 1 <commit>
# conflicts: edit, git add <file>, then
git cherry-pick --continue
# give up:
git cherry-pick --abort
git push -u origin feature/port-<name>
```
