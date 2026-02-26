# Multi-Agent Code Factory

Orchestrate multiple AI coding agents working in parallel. Includes claude-flow for swarm coordination, persistent memory across agents, structured planning with file-based task tracking, and git worktree workflows for parallel branches.

## What This Stack Includes

- **langgenius/dify** (⭐130375) — Production-ready platform for agentic workflow development.
- **crewAIInc/crewAI** (⭐44628) — Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks.
- **ComposioHQ/awesome-claude-skills** (⭐37799) — A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows
- **code-yeongyu/oh-my-opencode** (⭐34417) — the best agent harness
- **thedotmack/claude-mem** (⭐31035) — A Claude Code plugin that automatically captures everything Claude does during your coding sessions, compresses it with AI (using Claude's agent-sdk), and injects relevant context back into future sessions.
- **steveyegge/beads** (⭐17303) — Beads - A memory upgrade for your coding agent
- **maxritter/claude-codepro** (⭐1442) — The professional development environment for Claude Code. Claude Code is powerful. Pilot Shell makes it reliable. Start a task, grab a coffee, come back to production-grade code. Tests enforced. Context preserved. Quality automated.
- **zippoxer/subtask** (⭐302) — Claude Skill to do your tasks with subagents in Git worktrees

## Prerequisites

- A terminal with an AI coding agent installed (Claude Code, Cursor, Gemini CLI, or compatible)
- Node.js 18+ and npm/pnpm
- Git configured with GitHub access

## Setup Instructions

### 1. Create a workspace

Create a new directory for this stack's configuration, or use your existing project:

```
mkdir -p ~/.ai-stack && cd ~/.ai-stack
```

### 2. Install tools

Install each component. Adapt commands for your platform (the agent should resolve brew/apt/pacman automatically):

#### dify

Install from: https://github.com/langgenius/dify
Follow the repo's installation instructions.

#### crewAI

Install from: https://github.com/crewAIInc/crewAI
Follow the repo's installation instructions.

#### awesome-claude-skills

Install from: https://github.com/ComposioHQ/awesome-claude-skills
Follow the repo's installation instructions.

#### oh-my-opencode

Install from: https://github.com/code-yeongyu/oh-my-opencode
Follow the repo's installation instructions.

#### claude-mem

Install from: https://github.com/thedotmack/claude-mem
Follow the repo's installation instructions.

#### beads

Install from: https://github.com/steveyegge/beads
Follow the repo's installation instructions.

#### claude-codepro

Install from: https://github.com/maxritter/pilot-shell
Follow the repo's installation instructions.

#### subtask

Install from: https://github.com/zippoxer/subtask
Follow the repo's installation instructions.


### 3. Configure integration

Set up the orchestration layer to coordinate multiple agents. Configure shared context and task routing between agents.


### 4. Verify setup

Test that all components are working:

- Run a simple task that exercises the stack
- Check that all integrations respond correctly

## Tags

`claude-code` `orchestration` `multi-agent` `git`
