# Skills

Agent skills, one folder each under `skills/`.

| Skill | What it does |
| --- | --- |
| [`compass`](skills/compass/SKILL.md) | Audits a repository for how well it suits agentic development, highlights the areas that need attention, and records what you decide about each. Runs only when you ask for it by name. |

## Install

The skills follow the [Agent Skills](https://agentskills.io) format, so the same folder works in Claude Code, Codex, Cursor, and other tools that read it.

With the [`skills` CLI](https://github.com/vercel-labs/skills), which asks which of your tools to install into:

```sh
npx skills add stevl-dev/skills --skill compass        # into the current project
npx skills add stevl-dev/skills --skill compass -g     # for your user, in every project
```

By hand, copy or link a skill's folder into the folder your tool reads:

| Tool | One project | Your user |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` |

Cursor also reads the Claude Code and Codex folders.
From a clone of this repository, a link keeps your copy up to date with every pull:

```sh
ln -s "$PWD/skills/compass" ~/.claude/skills/compass
```

## Calling a skill

A skill that runs only when asked, such as `compass`, is called by name: `/compass` in Claude Code and Cursor, `$compass` in Codex.
Claude Code and Cursor honour its `disable-model-invocation` flag, and Codex the policy in its `agents/openai.yaml`.
A tool that honours neither sees only the description, which tells the agent not to start the skill on its own.

## Layout

```
skills/<name>/
  SKILL.md       entry point: when to use it, and the steps
  <topic>.md     longer docs, loaded only when SKILL.md points there
  agents/        settings for one tool, such as agents/openai.yaml for Codex
```

Only what an agent needs to run a skill lives here. Design records (decisions, backlog, test runs) are kept outside this repository.

## License

MIT, see [`LICENSE`](LICENSE). Reports and records a skill writes are yours: use them with no licence terms and no attribution.
