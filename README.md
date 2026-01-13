# Claude Code Ralph Skills

Collection of Claude Code skills for initializing and managing Ralph autonomous development projects.

## Overview

This repository contains skills that help developers set up and use [Ralph](https://github.com/frankbria/ralph-claude-code) for autonomous AI-driven development.

## Skills

### ralph-project-initiator

Automatically generates Ralph project configuration files (PROMPT.md, @fix_plan.md, specs/) based on a simple project description.

**Features:**
- No external API calls needed
- Generates complete Ralph configuration
- Supports any project type (web, backend, full-stack, data pipelines)
- Creates prioritized task lists

**Usage:**
1. Describe your project (tech stack, features, requirements)
2. AI generates all Ralph configuration files
3. Run `ralph --monitor` in your project directory

## Installation

### Via Claude Code Marketplace

```bash
# Register this marketplace
/plugin marketplace add hotwa/claude-code-ralph-skills

# Install specific plugin
/plugin install ralph-skills@hotwa/claude-code-ralph-skills
```

### Via Git Clone

```bash
# Clone entire marketplace
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/marketplace

# Or clone specific skill
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```

## Quick Start

### Setting Up Ralph for a New Project

1. **Describe your project** to the AI:
   > I want to build a web application with Vue 3 frontend, FastAPI backend, PostgreSQL database, supporting user authentication and file upload

2. **AI generates** these files:
   - `PROMPT.md` - Instructions for Ralph
   - `@fix_plan.md` - Prioritized tasks
   - `specs/requirements.md` - Technical specifications
   - `@AGENT.md` - Build commands

3. **Start Ralph**:
   ```bash
   cd /path/to/your/project
   ralph --monitor
   ```

## Repository Structure

```
claude-code-ralph-skills/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace configuration
├── skills/
│   └── ralph-project-initiator/
│       ├── SKILL.md              # Skill definition
│       └── README.md             # Skill documentation
├── README.md                      # This file
└── LICENSE                        # MIT License
```

## Requirements

- [Claude Code CLI](https://github.com/anthropics/claude-code)
- [Ralph](https://github.com/frankbria/ralph-claude-code)
  ```bash
  ~/.local/bin/claude-switch/tools/ralph-install-external.sh
  ```

## For BtToxin Pipeline Users

Pre-configured Ralph files already exist in the parent project:

- `/vol1/1000/docker_server/traefik/web/zly/PROMPT.md`
- `/vol1/1000/docker_server/traefik/web/zly/@fix_plan.md`
- `/vol1/1000/docker_server/traefik/web/zly/specs/requirements.md`
- `/vol1/1000/docker_server/traefik/web/zly/@AGENT.md`

Simply run:
```bash
cd /vol1/1000/docker_server/traefik/web/zly
ralph --monitor
```

## Contributing

1. Fork this repository
2. Add your skill to `skills/` directory
3. Update `marketplace.json` with new skill
4. Submit a pull request

## License

MIT License - see LICENSE file for details.

## Links

- **GitHub**: https://github.com/hotwa/claude-code-ralph-skills
- **Ralph**: https://github.com/frankbria/ralph-claude-code
- **Claude Code**: https://github.com/anthropics/claude-code
