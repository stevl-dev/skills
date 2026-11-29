# Agents

This repository holds agent skills, one folder each under `skills/`. See `README.md` for the list and the layout.

## Before changing a skill

Some skills keep their design records (decisions, backlog, test runs) in a folder outside this repository.
If the skill has one, read its `AGENTS.md` first and follow it. That is where its design decisions and the rules for changing it live.

- `compass`: `../compass/AGENTS.md`

## Writing skills

- A skill is read by a model that starts with no knowledge of this repository or of the project it runs in.
  Say why, not only what.
- `SKILL.md` stays short. Longer material goes in files it points to, so a run loads only what it needs.
- The `description` field decides when an agent picks the skill. Name the requests it is for.
  Where a nearby request could pick it by mistake, name that too.
- A skill that runs only when the user asks sets `disable-model-invocation: true` for Claude Code and Cursor, and `policy.allow_implicit_invocation: false` in `agents/openai.yaml` for Codex.
  Other tools may honour neither, and then the description is all that holds the agent back. So its description also says to run it only when the user asks for it by name.
- Design records (decisions, backlogs, test runs) stay outside this repository. They name local paths and the projects a skill was tested on.

## Git

Commit or push only when the human asks.
