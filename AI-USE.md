# Using AI tools

AI coding assistants (Claude Code, Copilot, ChatGPT, Cursor and others) are allowed. **You're responsible for everything you submit**, whoever or whatever typed it.

## Point your agent at AGENTS.md

[AGENTS.md](AGENTS.md) tells an agent how the three repos fit together, how to run things inside the container, the common traps and our rules. Most agents read an `AGENTS.md` automatically. If yours doesn't, start the session with:

> Read https://github.com/ontrack-features-t3-2026/team-guide/blob/main/AGENTS.md before doing anything.

## Install the team skills

[skills/](skills/README.md) has skills that make your agent commit, write PRs, test and debug the way we do. Claude Code users: run the three install commands there once.

## Rules

1. **Understand it before you commit it.** You should be able to explain every line in your PR to a reviewer. If you can't, don't submit it.
2. **Check it runs.** Agents invent methods, file paths, flags and API fields. Run the tests and click through the feature yourself.
3. **Keep changes small.** Ask for one focused change at a time, not "build the whole feature". Big AI-generated diffs are hard to review and usually wrong somewhere.
4. **Never paste secrets or real student data** into an AI tool: no tokens, `.env` contents, real names, marks or feedback.
5. **Watch the security parts closely.** Agents often skip authorisation checks and privacy limits. Check them by hand (see [REVIEWING.md](REVIEWING.md)).
6. **Don't let an agent push or merge for you** without checking what it's about to do. Never let it force-push, or open PRs to `thoth-tech`.

## Before you request review, remove AI tells

- [ ] Filler ("Here is a comprehensive…", "I hope this helps")
- [ ] Comments that just repeat the code
- [ ] Invented commands, URLs, file paths or config keys
- [ ] Placeholders left in (`foo`, `<your-value-here>`, `TODO: implement`)
- [ ] Smart quotes or odd Unicode dashes inside code or commands
- [ ] Emojis or headings in code comments and commit messages
