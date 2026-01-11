# OpenCode Custom Commands Collection

A curated collection of useful custom commands for [OpenCode](https://opencode.ai) - the open-source AI coding agent.

## What are Commands?

Commands are reusable prompts that you can run in OpenCode TUI by typing `/command-name`. They help automate repetitive tasks and standardize workflows.

## Installation

Copy any command files to your OpenCode command directory:

- **Per-project**: `.opencode/command/`
- **Global**: `~/.config/opencode/command/`

## Available Commands

### Git & Version Control

| Command | Description |
|---------|-------------|
| `/commit` | Smart git commit with conventional prefixes |
| `/breaking` | Breaking change release with CHANGELOG update |
| `/pr-review` | Review PR changes and suggest improvements |

### Code Quality

| Command | Description |
|---------|-------------|
| `/rmslop` | Remove AI-generated code slop |
| `/spellcheck` | Check spelling/grammar in markdown files |
| `/fix-types` | Fix TypeScript type errors |
| `/refactor` | Refactor code for maintainability |
| `/optimize` | Performance optimization analysis |

### Documentation

| Command | Description |
|---------|-------------|
| `/docs` | Add documentation to code |
| `/explain` | Explain code or concept in detail |

### Development

| Command | Description |
|---------|-------------|
| `/test-gen` | Generate unit tests for a file |
| `/debug` | Quick debug session helper |
| `/issues` | Search GitHub issues |

## Command Syntax

Commands support:

### Arguments
```markdown
Create component: $ARGUMENTS
$1 - first arg, $2 - second arg
```

### Shell Output
```markdown
!`git diff --stat`
```

### File References
```markdown
Review @src/components/Button.tsx
```

### Frontmatter Options
```yaml
---
description: Short description shown in TUI
model: anthropic/claude-sonnet-4-20250514  # Override default model
agent: plan  # Use specific agent
subtask: true  # Run as subagent
---
```

## Contributing

PRs welcome! When adding a command:

1. Use clear, descriptive filenames
2. Include a helpful `description` in frontmatter
3. Document what the command does in the prompt
4. Test with OpenCode before submitting

## Learn More

- [OpenCode Commands Documentation](https://opencode.ai/docs/commands)
- [OpenCode GitHub](https://github.com/anomalyco/opencode)
- [OpenCode Discord](https://opencode.ai/discord)

## License

MIT
