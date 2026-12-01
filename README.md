# add-new-agents

[![Claude Code](https://img.shields.io/badge/Claude%20Code-slash--command-blueviolet)](https://code.claude.com)
[![Scope](https://img.shields.io/badge/works--in-user%20%2B%20project%20scope-informational)](#how-it-works)

A maintenance slash command for **Claude Code** that gives every installed
custom agent its own `/` launcher command — so newly installed agents show up
in slash-command autocomplete immediately, without any manual file plumbing.

---

## Table of contents

- [The problem](#the-problem)
- [What it does](#what-it-does)
- [Installation](#installation)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Behavior details & edge cases](#behavior-details--edge-cases)
- [Generated launcher template](#generated-launcher-template)
- [FAQ](#faq)

---

## The problem

Claude Code supports two kinds of **custom subagents**, stored as Markdown
files with YAML frontmatter:

| Scope | Location | Available in |
|---|---|---|
| **User scope** | `~/.claude/agents/*.md` | All projects, every session |
| **Project scope** | `<project>/.claude/agents/*.md` | Only that project |

Here's the catch: **agents don't appear in the `/` slash-command
autocomplete.** You install a shiny new agent, type `/`, and it's nowhere to
be found. Typing the agent name to delegate work still works *if you happen to
remember it*, but there's no discoverability — no autocompletion, no
description shown in the menu.

The community workaround is a **per-agent launcher command**: a small `.md`
file in `.claude/commands/` (user or project scope, matching the agent) whose
only job is to invoke the agent with the `Agent` tool. Command files *do*
appear in the `/` autocomplete, so the launcher acts as the agent's public
entry point:

```
~/.claude/agents/code-reviewer.md          ← the agent (invisible in /)
~/.claude/commands/code-reviewer.md        ← the launcher (visible in /)
```

That's one hand-written file per agent, per scope, every time you install
something. Easy to forget, easy to misname, and impossible to keep in sync
when you install agents in batches.

## What it does

**`/add-new-agents`** is a single maintenance command that closes the gap:

1. **Inventories agents** — scans both `~/.claude/agents/` and
   `<project>/.claude/agents/`, recording each agent's name, its
   description/when-to-use summary, and its scope.
2. **Inventories commands** — scans `~/.claude/commands/` and
   `<project>/.claude/commands/`.
3. **Matches them** — an agent is "covered" only when a command file with the
   *exact same filename* exists in the *same scope*. A generic command like
   `my-agents` does **not** count.
4. **Creates what's missing** — for every uncovered agent, writes a
   ready-to-use launcher command in the agent's own scope, seeded with the
   agent's name and description. It **never overwrites** existing files.
5. **Reports** — prints a compact per-scope table of what exists and what was
   created, then reminds you when the new commands become visible.

If everything is already in sync, it prints:

```
All new agents contain its own command.
```

…touches nothing, and stops.

## Installation

The command is a single Markdown file: **`add-new-agents.md`**.

### User scope (recommended — available in every project)

Copy the file into your user commands directory:

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands" | Out-Null
Copy-Item .\add-new-agents.md "$env:USERPROFILE\.claude\commands\add-new-agents.md"
```

```bash
# macOS / Linux
mkdir -p ~/.claude/commands
cp add-new-agents.md ~/.claude/commands/add-new-agents.md
```

### Project scope (available only in one project)

```powershell
New-Item -ItemType Directory -Force .\.claude\commands | Out-Null
Copy-Item .\add-new-agents.md .\.claude\commands\add-new-agents.md
```

```bash
mkdir -p .claude/commands
cp add-new-agents.md .claude/commands/add-new-agents.md
```

After copying, type `/` and look for **add-new-agents** in the autocomplete
(reload happens on the next prompt; if it doesn't show, restart Claude Code).

> **Tip:** user scope is the natural home for this command — it's a tool you
> want wherever you install agents, not something tied to one repository.

## Usage

```
/add-new-agents
```

That's it — the command takes **no arguments** (anything you type after it is
ignored). Run it:

- **right after installing one or more new agents**, or
- **any time you want**, as an idempotent check — it's safe to re-run
  repeatedly because it only ever creates *missing* files.

### Example session

```
> /add-new-agents

| Agent                | Scope   | Command         |
|----------------------|---------|-----------------|
| code-reviewer        | user    | created         |
| frontend-developer   | user    | already exists  |
| api-mocker           | project | created         |

New commands appear in the `/` autocomplete after the session reloads
commands (usually on the next prompt or after restarting Claude Code).
Verify by typing `/` followed by the agent name.
```

## How it works

```
   ~/.claude/agents/                     ~/.claude/commands/
   ├── code-reviewer.md          ┌──►    ├── code-reviewer.md        ✔ covered
   ├── frontend-developer.md  ───┤  ──►  ├── frontend-developer.md   ✔ covered
   └── api-mocker.md             │       └── (missing!)              ✘
                                 │
   <project>/.claude/agents/    │       <project>/.claude/commands/
   └── api-mocker.md            └──►    └── api-mocker.md           ✚ created
```

**Matching rules (exact, per scope):**

- A **user-scope** agent is covered only by `~/.claude/commands/<agent-name>.md`.
- A **project-scope** agent is covered only by `<project>/.claude/commands/<agent-name>.md`.
- Agent name = the frontmatter `name:` field when present, otherwise the
  filename without `.md`.
- Built-in agents (`general-purpose`, `Explore`, `Plan`, `claude`,
  `statusline-setup`) are always excluded — they don't need launchers.

## Behavior details & edge cases

- **Idempotent.** Existing command files are never overwritten; only missing
  ones are created. Re-running on a synced setup is a no-op.
- **Missing project agents directory.** If `<project>/.claude/agents/`
  doesn't exist, the project-scope inventory is simply empty. The command
  still fixes the user scope, and it won't create anything in the project —
  no `.claude` folder appears just from running it.
- **Self-healing over time.** The moment a project gains its first agent,
  running `/add-new-agents` again creates `<project>/.claude/commands/`
  (including the folder itself) and the agent's launcher.
- **When autocomplete updates.** Newly created commands appear in the `/`
  autocomplete after the session reloads commands — usually on the next
  prompt, or after restarting Claude Code. Verify by typing `/` plus the
  agent name.
- **No surprises.** Every created launcher is seeded from the agent's own
  frontmatter, so descriptions in the autocomplete menu match the agent.

## Generated launcher template

For each missing agent, a file named `<agent-name>.md` is created in the
agent's scope with this template:

```markdown
---
description: Launch the <Agent Display Name> agent — <one-line summary>
argument-hint: [task prompt for the agent]
---

Launch the `<agent-name>` subagent (installed agent, scope: <scope>).

1. If $ARGUMENTS is empty, reply with the agent's description/when-to-use
   summary and stop — do not launch anything.
2. Otherwise launch the Agent tool with `subagent_type` set to
   `<agent-name>` and pass $ARGUMENTS as the task prompt.
3. Relay the agent's results back to the user.
```

The behavior this gives you in the terminal:

| You type | What happens |
|---|---|
| `/code-reviewer` | Shows the agent's when-to-use summary (a built-in "help" mode) |
| `/code-reviewer Review the auth module for CSRF issues` | Launches the agent with your prompt and relays its results |

## FAQ

**Why doesn't my installed agent show up when I type `/`?**
Agents and slash commands are separate registries in Claude Code. Agents live
in `.claude/agents/`, commands in `.claude/commands/`, and only commands are
autocomplete-suggestible. This command bridges the two automatically.

**Will it clobber my hand-written launcher commands?**
No. Matching is by exact filename in the same scope, and existing files are
never overwritten. If you've customized a launcher, it stays exactly as-is —
and its filename still counts as coverage.

**Does it work if I've only installed user-scope agents?**
Yes. The project scan simply finds nothing and the report covers only the
user scope.

**Can I run it before installing any agents?**
Yes — it will report that everything is in sync (an empty inventory has
nothing missing) and create nothing.

**Does the launcher replace the Agent tool?**
No — the launcher *uses* the Agent tool. It's a thin, discoverable wrapper so
you don't have to remember agent names or hand-type `subagent_type` values.

---

*Built as a Claude Code slash command. Works entirely from local files — no
network calls, no dependencies, no configuration.*
