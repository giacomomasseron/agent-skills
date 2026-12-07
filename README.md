# Agent Skills

A collection of skills for AI coding agents (Claude Code, Codex, Cursor, and others), installable with the [skills.sh](https://skills.sh) CLI.

## Skills

| Skill | Description |
| --- | --- |
| [database-architect](database-architect/SKILL.md) | Designs relational database schemas: domain analysis, ER diagram, tables in at least 3NF, inheritance mapping and naming conventions. Use it to design a new relational database, or when a new feature needs schema changes or migrations. |

## Installation

Skills are installed with the `skills` CLI from [skills.sh](https://skills.sh). It requires Node.js 22.20 or later.

### Install all skills

```bash
npx skills add giacomomasseron/agent-skills
```

The CLI asks which skills to install and which agents to install them for.

### Install a single skill

```bash
npx skills add giacomomasseron/agent-skills --skill database-architect
```

### List the available skills without installing

```bash
npx skills add giacomomasseron/agent-skills --list
```

### Options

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

### Update or remove

```bash
npx skills update
npx skills remove database-architect
```

See the [skills.sh CLI docs](https://skills.sh/docs/cli) for the full command reference.
