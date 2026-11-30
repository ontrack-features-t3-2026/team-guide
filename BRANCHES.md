# Branch register

Which shared branches exist, and what's on them. **Update this file whenever a shared branch is created, changes purpose, or is retired.**

## Shared branches (`ontrack-features-t3-2026`)

| Branch | Repos | What it is | Who can push |
|---|---|---|---|
| `11.1.x` | api, web, deploy | **The team branch.** The latest doubtfire-lms code (what Deakin runs), plus the T2 features we've reviewed and ported. All task PRs go here. Default branch in all three repos. | Nobody directly: PRs only, 1 approval, the lead merges |
| `t2-reference` | api, web, deploy | **T2 2026's work, read-only.** Used to review T2 features and port them to `11.1.x`. | Nobody: locked |

### What `11.1.x` started from (2026-11-29)

| Repo | Base | Plus |
|---|---|---|
| api | doubtfire-lms `11.1.x` at `de085e41` | Nothing yet |
| web | doubtfire-lms `11.1.x` at `ce0f2b245` | Nothing yet |
| deploy | doubtfire-lms `11.1.x` at `b591844` | `.gitmodules` points api and web at this organisation, branch `11.1.x` |

### What's on `t2-reference`

Renamed from `t3-keystone` on 2026-11-29. It's thoth-tech `11.0.x` (last synced with doubtfire-lms in July) plus T2's work, one merge commit per T2 PR:

| Repo | T2 PRs |
|---|---|
| api | thoth-tech #119–#127, then T2's final organisation changes (`bd8e372a`) |
| web | thoth-tech #534–#547, then T2's final organisation changes (`179b22c21`) |
| deploy | thoth-tech #43, then T2's dev setup |

To see one T2 PR's changes: `git log --merges --oneline origin/t2-reference`, then `git show -m --first-parent <merge commit>`.

## Other places code lives

| Where | Branch | Notes |
|---|---|---|
| `doubtfire-lms/*` | `11.1.x` | The original project, used in production at Deakin. Our `11.1.x` comes from here. We don't PR there. |
| `thoth-tech/*` | `11.0.x` | Thoth Tech's main line, behind doubtfire-lms. We've asked the maintainers for an `11.1.x` branch; finished features go there as PRs, opened by the lead. |
| `thoth-tech/*` | open PRs API #119–#127, web #534–#547, deploy #43 | T2's PRs against `11.0.x`. Same code as `t2-reference`. |
| `ontrack-features-t2-2026/*` | `11.0.x` | T2's organisation, read-only for us. Don't push there. |

## Your own branches

One per Planner card, named `<type>/<short-description>` (see [CONTRIBUTING.md](CONTRIBUTING.md)), always from `11.1.x`.

**Don't delete a branch after it merges.** The lead sends each feature to thoth-tech from its own branch (see below), then deletes it. GitHub's "Delete branch" button after a merge: leave it.

## Sending work upstream to thoth-tech

The lead does this, once a feature is merged into our `11.1.x` and works there. It needs thoth-tech to have an `11.1.x` branch, which we've asked the maintainers for.

- **One PR per feature, from that feature's own branch.** Our branches start from doubtfire-lms `11.1.x`, and so will thoth-tech's `11.1.x`, so the PR shows only the feature's commits.
- **Never PR our `11.1.x` itself upstream.** It holds every feature at once, so it would be one huge PR nobody can review.
- **Never PR into thoth-tech's `11.0.x`.** It's months behind doubtfire-lms, so the PR would drag in hundreds of their commits as well as ours.

```bash
gh pr create -R thoth-tech/doubtfire-web --base 11.1.x \
  --head ontrack-features-t3-2026:fix/sign-in-token-fragment
```

If a feature changes both api and web, open both PRs and link them, as we do inside the organisation.

**If the branch was already deleted,** rebuild it from the merged commit on our `11.1.x`:

```bash
git fetch origin
git fetch https://github.com/thoth-tech/doubtfire-web.git 11.1.x:thoth-11.1.x
git switch -c upstream/<feature> thoth-11.1.x
git cherry-pick -x <merged commit on origin/11.1.x>
git push -u origin upstream/<feature>
```

Use `-m 1` as well if the PR was merged with a merge commit rather than squashed.

Once the thoth-tech PR merges, the lead deletes the branch.
