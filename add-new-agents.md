---
description: Create launcher commands for installed agents that lack one
argument-hint: (no arguments needed)
---

# Sync agent launcher commands

Arguments provided by the user (ignore them): $ARGUMENTS

This command ensures every installed Claude Code agent has its own launcher
command (a `.md` file in `.claude/commands/`) so it appears in the `/`
slash-command autocomplete. Newly installed agents do NOT appear there by
default; a per-agent launcher command is the workaround.

## Step 1 — Inventory agents

List these two locations for `*.md` files:

- `~/.claude/agents/` (user scope, available in all projects)
- `.claude/agents/` in the current project (project scope, only if the
  directory exists)

For each file found, record:
- The agent **name**: the frontmatter `name:` field if present, otherwise the
  filename without the `.md` extension
- Its **description / when-to-use summary** (frontmatter `description:` or the
  opening paragraph, truncated to one line)
- Its **scope** (user or project)

Exclude built-in agents from any handling: `general-purpose`, `Explore`,
`Plan`, `claude`, `statusline-setup`.

## Step 2 — Inventory existing commands

List the matching command directories:

- `~/.claude/commands/*.md` (user scope)
- `.claude/commands/*.md` in the current project (project scope)

The filename without `.md` is the command name.

## Step 3 — Match agents to commands

Matching is an **exact filename match, per scope**:

- A user-scope agent is covered only by `~/.claude/commands/<agent-name>.md`
- A project-scope agent is covered only by `<project>/.claude/commands/<agent-name>.md`

A generic command such as `my-agents` does NOT count as covering an agent.

## Step 4 — Report or create

**If every installed agent has its matching command file**, print exactly:

```
All new agents contain its own command.
```

Then stop. Do not create anything.

**Otherwise, for each agent missing its command**, create a launcher command
file in the **same scope as the agent** (user-scope agent → `~/.claude/commands/`,
project-scope agent → `<project>/.claude/commands/`) named `<agent-name>.md`,
with this exact template (fill `<Agent Display Name>`, `<agent-name>` and
`<scope>` — `user` or `project` — from the agent file; derive the one-line
summary from the agent's description):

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

Never overwrite an existing command file; only create missing ones.

## Step 5 — Report

Present a compact table per scope:

| Agent | Scope | Command |
|---|---|---|
| ... | user / project | created / already exists |

Then remind the user: newly created commands appear in the `/` autocomplete
after the session reloads commands (usually on the next prompt or after
restarting Claude Code). Verify by typing `/` followed by the agent name.
