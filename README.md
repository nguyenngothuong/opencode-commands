# OpenCode Custom Commands Collection

A curated collection of useful custom commands for [OpenCode](https://opencode.ai) - the open-source AI coding agent.

## What are Commands?

Commands are reusable prompts that you can run in OpenCode TUI by typing `/command-name`. They help automate repetitive tasks and standardize workflows.

## Installation

Copy command files to your OpenCode command directory:

```bash
# Per-project (recommended)
cp git/*.md .opencode/command/
cp code-quality/*.md .opencode/command/

# Or global
cp git/*.md ~/.config/opencode/command/
```

## Available Commands

### 📁 `git/` - Git & Version Control

| Command | Description |
|---------|-------------|
| [`commit.md`](git/commit.md) | Smart git commit with conventional prefixes |
| [`breaking.md`](git/breaking.md) | Breaking change release with CHANGELOG update |
| [`pr-review.md`](git/pr-review.md) | Review PR changes and suggest improvements |
| [`issues.md`](git/issues.md) | Search GitHub issues |

### 📁 `code-quality/` - Code Quality

| Command | Description |
|---------|-------------|
| [`rmslop.md`](code-quality/rmslop.md) | Remove AI-generated code slop |
| [`spellcheck.md`](code-quality/spellcheck.md) | Check spelling/grammar in markdown files |
| [`fix-types.md`](code-quality/fix-types.md) | Fix TypeScript type errors |
| [`refactor.md`](code-quality/refactor.md) | Refactor code for maintainability |
| [`optimize.md`](code-quality/optimize.md) | Performance optimization analysis |

### 📁 `docs/` - Documentation

| Command | Description |
|---------|-------------|
| [`docs.md`](docs/docs.md) | Add documentation to code |
| [`explain.md`](docs/explain.md) | Explain code or concept in detail |

### 📁 `development/` - Development

| Command | Description |
|---------|-------------|
| [`test-gen.md`](development/test-gen.md) | Generate unit tests for a file |
| [`debug.md`](development/debug.md) | Quick debug session helper |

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

1. Put it in the appropriate category folder
2. Use clear, descriptive filenames
3. Include a helpful `description` in frontmatter
4. Document what the command does in the prompt
5. Test with OpenCode before submitting

## Community

Join our Vietnamese AI Coding community to share commands, tips & tricks:

[![Facebook Group](https://img.shields.io/badge/Facebook-Join%20Group-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/groups/729900670177437)

## Learn More

- [OpenCode Commands Documentation](https://opencode.ai/docs/commands)
- [OpenCode GitHub](https://github.com/anomalyco/opencode)
- [OpenCode Discord](https://opencode.ai/discord)
- [Facebook Community (Vietnamese)](https://www.facebook.com/groups/729900670177437)

## License

MIT
