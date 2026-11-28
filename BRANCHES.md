# Branch register

Which shared branches exist, and what's on them. **Update this file whenever a shared branch is created, changes purpose, or is retired.**

## Shared branches (`ontrack-features-t3-2026`)

| Branch | Repos | What it is | Who can push |
|---|---|---|---|
| `t3-keystone` | api, web, deploy | **The team branch.** All task PRs go here. Default branch in all three repos. | Nobody directly: PRs only, 1 approval, the lead merges |

### What `t3-keystone` started from (2026-11-28)

| Repo | Base | Plus |
|---|---|---|
| api | thoth-tech `11.0.x` | T2 thoth-tech PRs #119–#127, merged in order, and T2's final org changes (org API #179, #180) |
| web | thoth-tech `11.0.x` | T2 thoth-tech PRs #534–#547, merged in order, and T2's final org changes (org web #284) |
| deploy | thoth-tech `11.0.x` | T2 thoth-tech PR #43, and T2's later demo/dev setup. Submodules point to this organisation's api and web `t3-keystone`. |

So **all of T2 2026's Features work is already in `t3-keystone`**. Build on it; don't re-add it.

## Other places code lives

| Where | Branch | Notes |
|---|---|---|
| `thoth-tech/*` | `11.0.x` | Thoth Tech's main line. Finished T3 features go here as PRs, opened by the lead. |
| `thoth-tech/*` | open PRs API #119–#127, web #534–#547, deploy #43 | T2's work, **not merged yet**. Our upstream PRs depend on them. |
| `ontrack-features-t2-2026/*` | `11.0.x` | T2's organisation, read-only for us. Don't push there. |
| `doubtfire-lms/*` | – | Original open-source project. Thoth Tech syncs from it. We don't PR there. |

## Your own branches

Short-lived: one per Planner card, named `<type>/<short-description>` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Delete after merge.
