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

Short-lived: one per Planner card, named `<type>/<short-description>` (see [CONTRIBUTING.md](CONTRIBUTING.md)), always from `11.1.x`. Delete after merge.
