# Ralph Project Initiator

Claude Skill for initializing Ralph autonomous development loop from project description.

## What This Does

Provide a project description (tech stack, features, requirements), and this skill generates all Ralph configuration files:

- `PROMPT.md` - Core instructions for Ralph
- `@fix_plan.md` - Prioritized task list
- `specs/requirements.md` - Technical specifications
- `@AGENT.md` - Build commands (optional)

## Usage

1. **User describes project** - Tech stack, features, requirements
2. **AI generates files** - Creates all Ralph configuration files
3. **User starts Ralph** - Run `ralph --monitor`

## Example

**Input:**
> Build a gene analysis tool with Vue 3 + FastAPI, support .fna/.faa files, 16 concurrent tasks, Chinese/English i18n

**Output:**
> Generated PROMPT.md, @fix_plan.md, specs/requirements.md with all requirements configured

## Installation

```bash
# Via marketplace
/plugin marketplace add hotwa/claude-code-ralph-skills

# Or clone directly
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```

## Requirements

- Claude Code CLI
- Ralph: `~/.local/bin/claude-switch/tools/ralph-install-external.sh`

## After Setup

```bash
cd /path/to/project
ralph --monitor
```

## Files Generated

```
project/
├── PROMPT.md              # Required
├── @fix_plan.md           # Required
├── @AGENT.md              # Optional
└── specs/
    └── requirements.md    # Required
```

## Related

- **Ralph**: https://github.com/frankbria/ralph-claude-code
- **Marketplace**: `hotwa/claude-code-ralph-skills`
