# Ralph Project Initiator

[English](#english) | [中文](#中文)

---

<a id="english"></a>
## English

Claude Code skill for initializing [Ralph](https://github.com/frankbria/ralph-claude-code) autonomous development loop from a simple project description.

### What This Does

Provide a project description (tech stack, features, requirements), and this skill generates all Ralph configuration files:

- `PROMPT.md` - Core instructions for Ralph autonomous agent
- `@fix_plan.md` - Prioritized task list
- `specs/requirements.md` - Technical specifications
- `@AGENT.md` - Build commands (optional)

### Usage

1. **User describes project** - Tech stack, features, requirements
2. **AI generates files** - Creates all Ralph configuration files
3. **User starts Ralph** - Run `ralph --monitor`

### Example

**Input:**
> Build a gene analysis tool with Vue 3 + FastAPI, support .fna/.faa files, 16 concurrent tasks, Chinese/English i18n

**Output:**
> Generated PROMPT.md, @fix_plan.md, specs/requirements.md with all requirements configured

### Installation

```bash
# Via marketplace
/plugin marketplace add hotwa/claude-code-ralph-skills

# Or clone directly
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```

### Requirements

- Claude Code CLI
- Ralph: `~/.local/bin/claude-switch/tools/ralph-install-external.sh`

### After Setup

```bash
cd /path/to/project
ralph --monitor
```

### Files Generated

```
project/
├── PROMPT.md              # Required
├── @fix_plan.md           # Required
├── @AGENT.md              # Optional
└── specs/
    └── requirements.md    # Required
```

### Related

- **Ralph**: https://github.com/frankbria/ralph-claude-code
- **Marketplace**: hotwa/claude-code-ralph-skills

---

<a id="中文"></a>
## 中文

# Ralph Project Initiator

用于从简单的项目描述初始化 [Ralph](https://github.com/frankbria/ralph-claude-code) 自主开发循环的 Claude Code 技能。

### 功能说明

提供项目描述（技术栈、功能、需求），此技能将自动生成所有 Ralph 配置文件：

- `PROMPT.md` - Ralph 自主代理的核心指令
- `@fix_plan.md` - 优先级任务列表
- `specs/requirements.md` - 技术规范
- `@AGENT.md` - 构建命令（可选）

### 使用方法

1. **用户描述项目** - 技术栈、功能、需求
2. **AI 生成文件** - 创建所有 Ralph 配置文件
3. **用户启动 Ralph** - 运行 `ralph --monitor`

### 示例

**输入：**
> 构建一个基因分析工具，使用 Vue 3 + FastAPI，支持 .fna/.faa 文件，16 个并发任务，中英文国际化

**输出：**
> 自动生成 PROMPT.md、@fix_plan.md、specs/requirements.md，包含所有配置的需求

### 安装

```bash
# 通过 marketplace
/plugin marketplace add hotwa/claude-code-ralph-skills

# 或直接克隆
git clone https://github.com/hotwa/claude-code-ralph-skills ~/.claude/skills/ralph-project-initiator
```

### 系统要求

- Claude Code CLI
- Ralph: `~/.local/bin/claude-switch/tools/ralph-install-external.sh`

### 设置完成后

```bash
cd /path/to/project
ralph --monitor
```

### 生成的文件

```
project/
├── PROMPT.md              # 必需
├── @fix_plan.md           # 必需
├── @AGENT.md              # 可选
└── specs/
    └── requirements.md    # 必需
```

### 相关链接

- **Ralph**: https://github.com/frankbria/ralph-claude-code
- **Marketplace**: hotwa/claude-code-ralph-skills
