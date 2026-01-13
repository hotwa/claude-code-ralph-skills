# Claude Code Ralph Skills

[English](#english) | [中文](#中文)

---

<a id="english"></a>
## English

Collection of Claude Code skills for initializing and managing [Ralph](https://github.com/frankbria/ralph-claude-code) autonomous development projects.

### Overview

This repository contains skills that help developers set up and use **Ralph** - an autonomous AI-driven development tool for GitHub projects. These skills automatically generate Ralph configuration files based on your project requirements.

### Skills

#### ralph-project-initiator

Automatically generates Ralph project configuration files (`PROMPT.md`, `@fix_plan.md`, `specs/`) based on a simple project description.

**Features:**
- No external API calls needed
- Generates complete Ralph configuration
- Supports any project type (web, backend, full-stack, data pipelines)
- Creates prioritized task lists

**Usage:**
1. Describe your project (tech stack, features, requirements)
2. AI generates all Ralph configuration files
3. Run `ralph --monitor` in your project directory

### Installation

#### Via Claude Code Marketplace

```bash
# Register this marketplace
/plugin marketplace add hotwa/claude-code-ralph-skills

# Install specific plugin
/plugin install ralph-skills@hotwa/claude-code-ralph-skills
```

#### Via Git Clone

```bash
# Clone entire marketplace
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/marketplace

# Or clone specific skill
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```

### Quick Start

#### Setting Up Ralph for a New Project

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

### Repository Structure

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

### Requirements

- [Claude Code CLI](https://github.com/anthropics/claude-code)
- [Ralph](https://github.com/frankbria/ralph-claude-code)
  ```bash
  ~/.local/bin/claude-switch/tools/ralph-install-external.sh
  ```

### Contributing

1. Fork this repository
2. Add your skill to `skills/` directory
3. Update `marketplace.json` with new skill
4. Submit a pull request

### License

MIT License - see LICENSE file for details.

### Links

- **GitHub**: https://github.com/hotwa/claude-code-ralph-skills
- **Ralph**: https://github.com/frankbria/ralph-claude-code
- **Claude Code**: https://github.com/anthropics/claude-code

---

<a id="中文"></a>
## 中文

# Claude Code Ralph Skills

专门为 [Ralph](https://github.com/frankbria/ralph-claude-code) 自主开发项目设计的 Claude Code 技能集合。

### 概述

本仓库包含帮助开发者设置和使用 **Ralph** 的技能 - Ralph 是一个用于 GitHub 项目的自主 AI 驱动开发工具。这些技能可以根据您的项目需求自动生成 Ralph 配置文件。

### 技能列表

#### ralph-project-initiator

根据简单的项目描述自动生成 Ralph 项目配置文件（`PROMPT.md`、`@fix_plan.md`、`specs/`）。

**特性：**
- 无需外部 API 调用
- 生成完整的 Ralph 配置
- 支持任何项目类型（Web、后端、全栈、数据管道）
- 创建优先级任务列表

**使用方法：**
1. 描述您的项目（技术栈、功能、需求）
2. AI 自动生成所有 Ralph 配置文件
3. 在项目目录中运行 `ralph --monitor`

### 安装

#### 通过 Claude Code Marketplace

```bash
# 注册此 marketplace
/plugin marketplace add hotwa/claude-code-ralph-skills

# 安装特定插件
/plugin install ralph-skills@hotwa/claude-code-ralph-skills
```

#### 通过 Git Clone

```bash
# 克隆整个 marketplace
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/marketplace

# 或克隆特定技能
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```

### 快速开始

#### 为新项目设置 Ralph

1. **向 AI 描述您的项目**：
   > 我想构建一个 Web 应用程序，使用 Vue 3 前端、FastAPI 后端、PostgreSQL 数据库，支持用户认证和文件上传

2. **AI 自动生成**以下文件：
   - `PROMPT.md` - Ralph 的指令
   - `@fix_plan.md` - 优先级任务列表
   - `specs/requirements.md` - 技术规范
   - `@AGENT.md` - 构建命令

3. **启动 Ralph**：
   ```bash
   cd /path/to/your/project
   ralph --monitor
   ```

### 仓库结构

```
claude-code-ralph-skills/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace 配置
├── skills/
│   └── ralph-project-initiator/
│       ├── SKILL.md              # 技能定义
│       └── README.md             # 技能文档
├── README.md                      # 本文件
└── LICENSE                        # MIT 许可证
```

### 系统要求

- [Claude Code CLI](https://github.com/anthropics/claude-code)
- [Ralph](https://github.com/frankbria/ralph-claude-code)
  ```bash
  ~/.local/bin/claude-switch/tools/ralph-install-external.sh
  ```

### 贡献

1. Fork 本仓库
2. 将您的技能添加到 `skills/` 目录
3. 使用新技能更新 `marketplace.json`
4. 提交 pull request

### 许可证

MIT License - 详见 LICENSE 文件。

### 相关链接

- **GitHub**: https://github.com/hotwa/claude-code-ralph-skills
- **Ralph**: https://github.com/frankbria/ralph-claude-code
- **Claude Code**: https://github.com/anthropics/claude-code
