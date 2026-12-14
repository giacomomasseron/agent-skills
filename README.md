# Agent Skills

A collection of skills for AI coding agents (Claude Code, Codex, Cursor, and others). Claude Code users can install them from this repo's plugin marketplace. Other agents use the [skills.sh](https://skills.sh) CLI.

## Skills

| Skill | Description |
| --- | --- |
| [database-architect](skills/database-architect/SKILL.md) | Designs relational database schemas: domain analysis, ER diagram, tables in at least 3NF, inheritance mapping and naming conventions. Use it to design a new relational database, or when a new feature needs schema changes or migrations. |

## Installation

### Claude Code

This repo is a Claude Code plugin marketplace, so no Node.js is needed. All the skills come in one plugin, `agent-skills`.

In a Claude Code session (version 2.1.275 or later):

```
/plugin install agent-skills --marketplace giacomomasseron/agent-skills
```

From a terminal (version 2.1.292 or later):

```bash
claude plugin install agent-skills --marketplace giacomomasseron/agent-skills
```

On older versions, add the marketplace first, then install the plugin:

```
/plugin marketplace add giacomomasseron/agent-skills
/plugin install agent-skills@giacomomasseron-skills
```

The plugin is installed for your user by default. Add `--scope project` to the terminal command to install it for the current project and share it through `.claude/settings.json`.

#### Update or remove

```bash
claude plugin marketplace update giacomomasseron-skills
claude plugin update agent-skills@giacomomasseron-skills
claude plugin uninstall agent-skills@giacomomasseron-skills
```

Restart Claude Code after updating, or run `/reload-plugins`.

Updates aren't automatic by default. To get new versions without running these commands, turn on auto-update: run `/plugin`, open the **Marketplaces** tab, select `giacomomasseron-skills` and turn auto-update on. Claude Code then checks for updates in each new session.

### Other agents (skills CLI)

Skills are installed with the `skills` CLI from [skills.sh](https://skills.sh). It requires Node.js 22.20 or later.

#### Install all skills

```bash
npx skills add giacomomasseron/agent-skills
```

The CLI asks which skills to install and which agents to install them for.

#### Install a single skill

```bash
npx skills add giacomomasseron/agent-skills --skill database-architect
```

#### List the available skills without installing

```bash
npx skills add giacomomasseron/agent-skills --list
```

#### Options

| Option | Description |
| --- | --- |
| `-s, --skill <names...>` | Install only the named skills (`'*'` installs all of them) |
| `-a, --agent <agents...>` | Target specific agents, e.g. `claude-code`, `codex`, `cursor` |
| `-g, --global` | Install for your user (`~/<agent>/skills/`) instead of the current project |
| `-y, --yes` | Skip the prompts |

For example, to install `database-architect` globally for Claude Code without prompts:

```bash
npx skills add giacomomasseron/agent-skills --skill database-architect -a claude-code -g -y
```

#### Update or remove

```bash
npx skills update
npx skills remove database-architect
```

`npx skills update` only updates skills you already have. To also install skills added to this repo since your last install, run:

```bash
npx skills update --discover
```

See the [skills.sh CLI docs](https://skills.sh/docs/cli) for the full command reference.

## Adding a skill

Put the skill in its own folder under `skills/` (`skills/<skill-name>/SKILL.md`), and add a row for it to the table above. The Claude Code plugin and the skills CLI both pick it up from there, so [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) doesn't need to change. Check the plugin with:

```bash
claude plugin validate .
```
