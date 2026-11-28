# Agent skills

Skills are instruction files an AI coding agent loads when a task matches. These ones keep agent work in line with how this team commits, opens PRs, tests and debugs.

| Skill | The agent uses it when | Source |
|---|---|---|
| [commit](commit/SKILL.md) | Making a commit: one change per commit, Conventional Commits, nothing secret staged, no AI trailers | Ours |
| [pull-request](pull-request/SKILL.md) | Writing a PR description with our template and real evidence | Ours, Summary visuals adapted from Matt Pocock's `pr` |
| [tdd](tdd/SKILL.md) | Building a feature or fix test-first | Matt Pocock, with OnTrack test commands added |
| [diagnosing-bugs](diagnosing-bugs/SKILL.md) | Something's broken, failing or slow: build a repro loop before guessing | Matt Pocock |
| [grilling](grilling/SKILL.md) | You want your plan questioned before you code it | Matt Pocock |
| [handoff](handoff/SKILL.md) | Ending a session: writes a summary for the next agent session | Matt Pocock |

## Install (Claude Code)

Clone the team guide once, then link the skills into your personal skills folder so `git pull` keeps them up to date:

```bash
git clone https://github.com/ontrack-features-t3-2026/team-guide.git ~/team-guide
mkdir -p ~/.claude/skills
for s in ~/team-guide/skills/*/; do ln -sfn "$s" ~/.claude/skills/"$(basename "$s")"; done
```

Start a new Claude Code session; the skills load at startup. Claude picks one when a task matches its description, and you can also ask for one by name ("use the commit skill").

To update later: `git -C ~/team-guide pull`.

## Other agents

- **Agents that read `AGENTS.md`** (Codex, Cursor, Copilot and others): the team guide's [AGENTS.md](../AGENTS.md) points them here. You can also tell the agent: "Before committing, read `skills/commit/SKILL.md` in the team guide and follow it."
- Each `SKILL.md` is plain Markdown, so you can paste it into any chat-based tool.

## Want more?

The full set Matt Pocock publishes is at [mattpocock/skills](https://github.com/mattpocock/skills) (team lead's fork: [Aarav261/skills](https://github.com/Aarav261/skills)). Install from there if you want others, for example `code-review` or `to-spec`. Some of them expect an issue tracker setup we don't use, so check what a skill does before relying on it.

If you change a skill here, open a PR like any other change. Keep skills short and specific to how we work.

## Credits

`tdd`, `diagnosing-bugs`, `grilling` and `handoff` are copied from [mattpocock/skills](https://github.com/mattpocock/skills) at commit `bbadaa6`, under the MIT licence in [LICENSE-mattpocock-skills](LICENSE-mattpocock-skills). `tdd` is lightly edited: references to skills not included here are removed and an "In OnTrack" section is added. The visual menu in `pull-request` comes from Matt Pocock's `pr` skill, which credits Dex Horthy's `show-me` skill.
