# Forge

Forge is a Claude Code plugin consolidating requirements generation, phase-based execution, and specialized subagents into a unified development workflow.

## Plugin Structure

```
.claude-plugin/plugin.json   # Plugin manifest (name, version, description)
skills/<name>/SKILL.md        # Skills (model/user-invokable capabilities)
agents/<name>.md              # Subagent definitions
commands/<name>.md            # User-invokable commands
hooks/hooks.json              # Event-driven shell hooks
CLAUDE.md                     # This file — project conventions
```

Only `plugin.json` goes in `.claude-plugin/`. All other components go in their respective top-level directories.

## Naming Conventions

- All component names use **lowercase with hyphens**: `my-skill-name`, `code-reviewer`
- Skill directories: `skills/<skill-name>/SKILL.md`
- Agent files: `agents/<agent-name>.md`
- Command files: `commands/<command-name>.md`

## Development Workflow

1. Load forge while developing it:
   ```bash
   claude --plugin-dir .
   ```
2. After any change to plugin files, restart Claude Code to reload.
3. Use `/forge:guide` as a reference when adding new components.

## Testing

After each change:
1. Restart Claude Code with `claude --plugin-dir .`
2. Verify the plugin loads without errors
3. Test the new or modified component
4. Confirm existing components still work

## Dogfooding

Always load forge while developing it. Use `/forge:guide` when adding new components. The plugin should be used to build itself wherever possible.

## Commits

Commit after each working component addition. Keep commits focused on a single component or change.
