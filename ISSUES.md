# Reporting bugs and ideas (GitHub Issues)

Found something broken, or have an idea? Open an **issue** in this repo. It takes two minutes, and nothing gets lost in the team chat.

**Where:** [team-guide → Issues → New issue](https://github.com/ontrack-features-t3-2026/team-guide/issues/new/choose)

We keep all issues here, even for api and web bugs, so there's one list to check. (Issues are turned off on the forked code repos.)

## Issues vs the Planner board

| | GitHub Issues | Planner |
|---|---|---|
| **For** | Reporting: "this is broken", "this would help" | Planning: the work we've agreed to do this sprint |
| **Who adds** | Anyone, any time | The lead, from triaged issues and the backlog |
| **Lives** | Until fixed or closed | For the sprint |

An issue isn't a promise that someone will work on it. It's a report. The lead goes through new issues and either puts them on the Planner board, asks a question, or closes them.

```
you find a bug → open an issue → lead triages (weekly)
                                     ├─ small and clear → "good first issue", anyone can pick it up
                                     ├─ real work → Planner card, assigned in the sprint
                                     └─ duplicate / not a bug / won't fix → closed with a reason
```

## Opening an issue

1. Go to **New issue** and pick **Bug report** or **Idea or improvement**.
2. **Search first.** Type a keyword into the issue search. If it's already there, add a comment ("also happens for me as `atutor`") instead of a new issue.
3. Fill in the form. For a bug, the most useful parts are:
   - **Steps to reproduce:** numbered, starting from "sign in as …". Someone else should be able to follow them and see the same thing.
   - **Expected vs actual:** what should happen, and what did.
   - **Evidence:** a screenshot, or the error text pasted as text (not a photo of your screen).
4. One problem per issue. Two bugs means two issues.

**Good title:** `[PPI] Peer progress card shows 0% for a unit with 30 students`
**Bad title:** `PPI broken` or `bug`

**Never paste** passwords, tokens, `.env` contents or real student data into an issue. This repo is public. Use the test accounts and test data only. Security problems, such as a student being able to see another student's work: don't open an issue; message the lead directly.

## Picking one up

- Issues labelled **`good first issue`** or **`help wanted`** are free to take. Comment "I'll take this", and the lead assigns you.
- Other issues: ask the lead first, as they may already be on someone's Planner card.
- Make a branch from `t3-keystone` as usual ([CONTRIBUTING.md](CONTRIBUTING.md)) and put this in the PR description:
  ```
  Fixes ontrack-features-t3-2026/team-guide#12
  ```
  The PR lives in a different repo from the issue, so use the full `owner/repo#number` form. This links the two, but GitHub won't close the issue by itself (it only does that for merges into a repo's default branch), so the lead closes it after merging.

## Labels

| Label | Means |
|---|---|
| `bug` | Something that worked, or should work, doesn't |
| `enhancement` | An idea or improvement |
| `accessibility` | Keyboard, screen reader, contrast or zoom problems |
| `documentation` | The team guide or code docs are wrong or missing |
| `question` | Not sure if it's a bug; needs discussion |
| `good first issue` | Small and well described; good for a first PR |
| `help wanted` | Free for anyone to pick up |
| `duplicate`, `invalid`, `wontfix` | Reasons an issue is closed |

The form sets `bug` or `enhancement` for you. The lead adds the rest during triage.

## For the lead: weekly triage

For each new issue:
1. Can you reproduce it, or is something missing? If missing, ask in a comment and add `question`.
2. Label it, and add `good first issue` if it suits.
3. Real work: create a Planner card with a link to the issue, and comment on the issue with the card name.
4. Duplicate or won't fix: close it with a one-line reason.
