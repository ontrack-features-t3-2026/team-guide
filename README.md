# OnTrack Features T3 2026 – Start Here

The team guide for the OnTrack Features team, Trimester 3 2026 (Thoth Tech).
Organisation: [`ontrack-features-t3-2026`](https://github.com/ontrack-features-t3-2026)

## New to the team? Do these in order

1. **Get access:** send the team lead your GitHub username, then accept the organisation invite.
2. **Set up OnTrack locally:** [SETUP.md](SETUP.md). About an hour the first time.
3. **Learn the words:** [GLOSSARY.md](GLOSSARY.md). Unit, project, task definition, PPI…
4. **Learn how we work:** [CONTRIBUTING.md](CONTRIBUTING.md). Branches, commits, PRs.
5. **Pick a card** on the Planner board, and make your first PR.

## The guide

| File | Read it when |
|---|---|
| [SETUP.md](SETUP.md) | Getting OnTrack running on your machine |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Before your first change: the workflow from card to merged PR |
| [FEATURE-REVIEW.md](FEATURE-REVIEW.md) | You've been given a T2 feature area to test |
| [CHERRY-PICK.md](CHERRY-PICK.md) | Porting a T2 PR from `t2-reference` onto `11.1.x` |
| [REVIEWING.md](REVIEWING.md) | Someone asks you to review their PR |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Something's broken |
| [ISSUES.md](ISSUES.md) | You found a bug or have an idea: report it as a GitHub issue |
| [BRANCHES.md](BRANCHES.md) | You're unsure which branch to use, or what's already on `11.1.x` |
| [GLOSSARY.md](GLOSSARY.md) | You meet a word you don't know |
| [AI-USE.md](AI-USE.md) | You're using Claude, Copilot, ChatGPT or similar |
| [AGENTS.md](AGENTS.md) | Instructions for AI coding agents. Point your agent here. |
| [skills/](skills/README.md) | Agent skills for commits, PRs, TDD and debugging. Install once. |
| [templates/pull_request_template.md](templates/pull_request_template.md) | Opening a PR. Copy it into the description. |

## The repos

| Repo | What it is |
|---|---|
| [doubtfire-deploy](https://github.com/ontrack-features-t3-2026/doubtfire-deploy) | Start here. Holds the dev container and the other two repos (as submodules). |
| [doubtfire-api](https://github.com/ontrack-features-t3-2026/doubtfire-api) | Backend: Ruby on Rails API, database, background jobs |
| [doubtfire-web](https://github.com/ontrack-features-t3-2026/doubtfire-web) | Frontend: Angular app |

All three use **`11.1.x`** as the team branch: the latest doubtfire-lms code, the version Deakin runs. T2 2026's work is kept on the read-only **`t2-reference`** branch and ported over feature by feature.

## How work flows

```
Planner card → your branch (from 11.1.x) → PR into 11.1.x → 1 approval → lead merges
                                                                                        ↓
                                                  finished feature → lead opens PR to thoth-tech
```

## Quick reference

- **App:** http://localhost:4200
- **API docs:** http://localhost:3000/api/docs/
- **Test logins** (password `password`): `student_1`, `atutor`, `aconvenor`, `aadmin`
- **Help:** post in the team chat with the exact error and what you ran.
- **Found a bug?** [Open an issue](https://github.com/ontrack-features-t3-2026/team-guide/issues/new/choose).
