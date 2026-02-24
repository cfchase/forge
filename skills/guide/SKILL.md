---
description: Self-documenting reference for building the forge plugin. Covers plugin structure, skills, agents, commands, hooks, and testing.
disable-model-invocation: true
---

# Forge Guide

## Forge Overview

Forge is a unified development workflow plugin for Claude Code. It consolidates the best patterns from three existing plugins:

- **spec-kit** — Requirements generation with artifact-level compatibility. Forge runs its own workflow but outputs documents in spec-kit's format. No code dependency, just format alignment. Tagged with compatible spec-kit version.
- **get-shit-done** — Phase-based execution, parallel agents, and context engineering.
- **SuperClaude** — Specialized subagents for different development tasks (researcher, architect, reviewer, etc.).

### Vision

The forge workflow follows a four-stage pipeline:

1. **Spec** — Generate requirements and specifications
2. **Plan** — Break work into phases with detailed plans
3. **Execute** — Run plans with specialized subagents, parallelized where possible
4. **Verify** — Validate that deliverables match requirements

---

## Adding a Skill

Skills are model-invokable (or user-invokable) capabilities that provide specialized knowledge or workflows.

### File Location

```
skills/<skill-name>/SKILL.md
```

### Format

Each skill is a Markdown file with YAML frontmatter:

```markdown
---
description: Brief description of what this skill does
disable-model-invocation: true
---

# Skill Title

Skill content goes here...
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | Short description shown in skill listings |
| `disable-model-invocation` | No | Set to `true` to prevent the model from auto-invoking this skill. User must invoke explicitly via `/forge:<skill-name>`. |

### Naming Conventions

- Use **lowercase with hyphens** for skill directory names: `my-skill-name`
- The skill is invoked as `/forge:<skill-name>`
- Keep names short and descriptive

### Example

A skill at `skills/review/SKILL.md` is invoked as `/forge:review`.

---

## Adding an Agent

Agents are specialized subagents that Claude dispatches via the `Task` tool to handle specific types of work autonomously.

### File Location

```
agents/<agent-name>.md
```

### Format

Each agent is a Markdown file with YAML frontmatter:

```markdown
---
name: agent-name
description: What this agent specializes in
tools:
  - Read
  - Grep
  - Glob
  - Bash
model: sonnet
permissionMode: auto
maxTurns: 30
---

# Agent Title

System prompt and instructions for the agent...
```

### Key Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Agent identifier, used when dispatching |
| `description` | Yes | Describes the agent's specialty. Claude uses this to decide when to dispatch. |
| `tools` | Yes | List of tools the agent has access to |
| `model` | No | Model to use (`sonnet`, `opus`, `haiku`). Defaults to parent model. |
| `permissionMode` | No | `auto` for autonomous execution, `default` for normal permissions |
| `maxTurns` | No | Maximum number of agentic turns before stopping |

### How Dispatch Works

When a task matches an agent's description, Claude uses the `Task` tool with `subagent_type` set to the agent's name. The agent runs autonomously with its own tools and context, then returns results to the parent conversation.

### Naming Conventions

- Use **lowercase with hyphens** for agent file names: `code-reviewer.md`

---

## Adding a Command

Commands are user-invokable workflows that orchestrate multi-step processes.

### File Location

```
commands/<command-name>.md
```

### Format

```markdown
---
description: What this command does
argument-hint: "<required-arg> [optional-arg]"
---

# Command Title

Command instructions...
```

### How Commands Differ from Skills

| Aspect | Skill | Command |
|--------|-------|---------|
| Invocation | `/forge:<name>` | `/forge:<name>` |
| Model-invocable | Yes (unless disabled) | No (user-invoked only) |
| Purpose | Provide knowledge/patterns | Orchestrate workflows |
| Typical use | Reference material, guidelines | Multi-step processes |

### Key Fields

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | Short description of the command |
| `argument-hint` | No | Shows usage hint, e.g. `<phase-number>` |

---

## Adding Hooks

Hooks are shell commands that execute automatically in response to Claude Code events.

### File Location

```
hooks/hooks.json
```

### Format

```json
{
  "hooks": {
    "SessionStart": [
      {
        "command": "echo 'Session started'",
        "description": "Run on session start"
      }
    ],
    "PreToolUse": [
      {
        "command": "./hooks/pre-tool.sh",
        "description": "Validate before tool execution",
        "toolNames": ["Bash"]
      }
    ],
    "PostToolUse": [
      {
        "command": "./hooks/post-tool.sh",
        "description": "React after tool execution",
        "toolNames": ["Write", "Edit"]
      }
    ]
  }
}
```

### Available Events

| Event | When It Fires |
|-------|---------------|
| `SessionStart` | When a Claude Code session begins |
| `PreToolUse` | Before a tool is executed (can block the tool) |
| `PostToolUse` | After a tool finishes executing |

### When to Use Hooks

- **SessionStart** — Load context, set environment variables, display reminders
- **PreToolUse** — Validate operations, enforce rules, prevent dangerous commands
- **PostToolUse** — Run linters, format code, update state after file changes

---

## Testing Your Changes

### Development Workflow

1. **Load the plugin locally:**
   ```bash
   claude --plugin-dir .
   ```
   Run this from the forge repo root directory.

2. **After any change to plugin files**, restart Claude Code to reload:
   ```bash
   # Exit current session, then:
   claude --plugin-dir .
   ```

3. **Verify the plugin loads** — Check that no errors appear on startup.

4. **Test your component:**
   - **Skills:** Invoke with `/forge:<skill-name>` and verify the content appears
   - **Agents:** Trigger a task that matches the agent's description
   - **Commands:** Run `/forge:<command-name>` with appropriate arguments
   - **Hooks:** Trigger the relevant event and check behavior

5. **Use `/forge:guide`** as a reference when adding new components.

### Quick Verification Checklist

- [ ] Plugin loads without errors
- [ ] New component appears in available skills/agents list
- [ ] Component behaves as expected when invoked
- [ ] Existing components still work (no regressions)

---

## Forge Roadmap

Planned features for future phases:

- **Requirements generation** — Forge's own spec workflow, outputting spec-kit-compatible artifacts
- **Specialized subagents** — Researcher, architect, reviewer agents for different development tasks
- **Phase-based planning** — Commands to break work into phases with detailed plans
- **Phase execution** — Execute plans with progress tracking and verification
- **Parallel agent execution** — Run independent tasks concurrently with context engineering
- **Context management** — Smart context loading and handoff between sessions
