# agent-skills

A small subset of the skills I built/use frequently.

## Install

```bash
npx skills add ChristopherScot/agent-skills
```

It lists the skills in this repo and asks which to install and for which agents (Claude Code, Codex, Cursor and others). Each skill checks its own dependencies and asks before installing anything.

## ⚠️ Use at your own risk

**Everything in this repo is vibe coded.** It was written by an AI, steered by me, and tested only as far as "it worked on my machine for the thing I was doing."

- Nothing here has been reviewed line by line.
- Nothing here has tests worth trusting.
- Skills can run shell commands, write files, and call external services. Read one before you install it.
- Anything may change or break without notice.

No warranty, no support, no promises. If you use any of it, you own the outcome.

## Credits

- `test-behavior-not-implementation` is adapted from `principle-test-behavior-not-implementation` in [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, through the [pstack-codex](https://github.com/ScriptedAlchemy/pstack-codex) port. It uses the MIT License (see the `LICENSE` file in the skill's folder). I shortened the name, removed a link to a Codex-only file, and added the "Prove each test" section.
