---
name: ralph-project-initiator
description: "Automatically generates Ralph project configuration files (PROMPT.md, @fix_plan.md, specs/) based on project description. No API calls needed - just describe your project and AI creates all Ralph configuration files."
---

# Ralph Project Initiator

Initialize Ralph autonomous development loop from a simple project description. AI generates all required configuration files automatically.

## What This Skill Does

Given a project description, this skill generates:

| File | Required | Purpose |
|------|----------|---------|
| `PROMPT.md` | ✅ Yes | Core instructions for Ralph autonomous agent |
| `@fix_plan.md` | ✅ Yes | Prioritized task list |
| `specs/requirements.md` | ✅ Yes | Technical specifications |
| `@AGENT.md` | No | Build/test commands (optional) |

## Usage

When user wants to set up Ralph for a new project:

### Step 1: Collect Project Description

Extract from user:
- Project name and purpose
- Tech stack (frontend, backend, database)
- Key features and requirements
- File format requirements (if applicable)
- Deployment target
- Any specific constraints

### Step 2: Generate Ralph Files

AI automatically creates all configuration files based on the description.

### Step 3: User Starts Ralph

```bash
cd /path/to/project
ralph --monitor
```

## Example Workflow

**User Input:**
> I want to build a gene analysis web tool with Vue 3 frontend, FastAPI backend, support .fna/.faa files, 16 concurrent tasks, Chinese/English i18n

**AI Generates:**
1. `PROMPT.md` - Project-specific instructions for Ralph
2. `@fix_plan.md` - Prioritized tasks (P0: Backend, P1: Frontend, etc.)
3. `specs/requirements.md` - API specs, file formats, concurrency control
4. `@AGENT.md` - Build commands for Vue + FastAPI

## Ralph File Templates

### PROMPT.md Structure
```markdown
# Ralph Development Instructions

## Context
You are Ralph, an autonomous AI development agent working on {PROJECT_NAME} project.

## Current Objectives
1. Study specs/* to learn about the project specifications
2. Review @fix_plan.md for current priorities
3. Implement the highest priority item using best practices
4. Use parallel subagents for complex tasks (max 100 concurrent)
5. Run tests after each implementation
6. Update documentation and @fix_plan.md

## 🧪 Testing Guidelines (CRITICAL)
- LIMIT testing to ~20% of your total effort per loop
- PRIORITIZE: Implementation > Documentation > Tests
- Only write tests for NEW functionality you implement

## Project Requirements
- {requirement_1}
- {requirement_2}

## Technical Constraints
- Frontend: {frontend_stack}
- Backend: {backend_stack}
- Database: {database}
- Deployment: {deployment}

## Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Current Task
Follow @fix_plan.md and choose the most important item to implement next.

---RALPH_STATUS---
STATUS: IN_PROGRESS | COMPLETE | BLOCKED
TASKS_COMPLETED_THIS_LOOP: <number>
FILES_MODIFIED: <number>
TESTS_STATUS: PASSING | FAILING | NOT_RUN
WORK_TYPE: IMPLEMENTATION | TESTING | DOCUMENTATION | REFACTORING
EXIT_SIGNAL: false | true
RECOMMENDATION: <one line summary>
---END_RALPH_STATUS---
```

### @fix_plan.md Structure
```markdown
# Ralph Fix Plan

## High Priority
- [ ] Critical task 1
- [ ] Critical task 2

## Medium Priority
- [ ] Important task 1
- [ ] Important task 2

## Low Priority
- [ ] Optional task 1

## Completed
- [x] Project initialization
```

### specs/requirements.md Structure
```markdown
# Technical Specifications

## System Architecture
- Frontend: {frontend}
- Backend: {backend}
- Database: {database}

## API Specifications
- POST /api/tasks - Create task
- GET /api/tasks/{id} - Get status
- GET /api/tasks/{id}/download - Download
- DELETE /api/tasks/{id} - Delete

## File Format Support
- {format_1}: .ext1
- {format_2}: .ext2

## Performance Requirements
- Max concurrent: {number}
- Timeout: {value}
- File size limit: {value}

## Deployment
- Docker: yes/no
- Target: {domain}
```

## No External API Required

This skill generates files locally from project description. No Claude API calls needed during file generation.

## Integration

Generated files are compatible with:
- https://github.com/frankbria/ralph-claude-code

After files are created:
```bash
ralph --monitor
```

## Best Practices

1. **Be specific** about tech stack and requirements
2. **Prioritize** tasks clearly (P0, P1, P2)
3. **Define success criteria** measurably
4. **Include constraints** (performance, security)
5. **Specify deployment** requirements

## Supported Project Types

- Web applications (Vue, React, etc.)
- Backend services (FastAPI, Express, etc.)
- Full-stack projects
- Data processing pipelines
- Any project suitable for autonomous AI development

## Related Skills

This skill is part of the `ralph-skills` plugin. Other skills in this collection:
- ralph-runner (coming soon) - Manage running Ralph loop

## Installation

### Option 1: Register Marketplace
```bash
/plugin marketplace add hotwa/claude-code-ralph-skills
```

### Option 2: Install Specific Plugin
```bash
/plugin install ralph-skills@hotwa/claude-code-ralph-skills
```

### Option 3: Clone Directly
```bash
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```
