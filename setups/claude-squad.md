# Claude Squad

> Manage multiple AI agents in parallel (Aider, Claude Code, Codex, etc.)

**Author:** [smtg-ai](https://github.com/smtg-ai)  
**Repo:** [smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad)  
**Stars:** 5,800+ | **Tool:** Multi-tool

## The Problem

You want to run multiple agents simultaneously:
- One agent refactoring auth
- Another writing tests
- A third researching an API

Switching between terminal windows is chaos.

## The Solution

Claude Squad is a TUI (terminal UI) that manages multiple agent sessions:

```
┌─────────────────────────────────────────────────┐
│ Claude Squad                                     │
├──────────────┬──────────────┬───────────────────┤
│ Agent 1      │ Agent 2      │ Agent 3           │
│ [refactor]   │ [tests]      │ [research]        │
│ ████████░░   │ ██████████   │ ███░░░░░░░        │
│ In progress  │ Complete     │ Running           │
└──────────────┴──────────────┴───────────────────┘
```

## Features

- **Multi-agent**: Run Claude Code, Aider, Codex simultaneously
- **Git worktrees**: Each agent in isolated branch
- **Status tracking**: See all agent progress
- **Session persistence**: Resume agents across restarts
- **Output capture**: Review what each agent did

## Workflow

1. **Start squad**: `claude-squad`
2. **Spawn agent**: `n` (new agent)
3. **Assign task**: Type task, select tool (Claude Code, Aider, etc.)
4. **Monitor**: Watch progress in split view
5. **Review**: Check outputs when done
6. **Merge**: Combine agent work via git

## Why Parallel Agents

Serial work:
```
Task A (30 min) → Task B (20 min) → Task C (15 min) = 65 min
```

Parallel agents:
```
Task A ─┐
Task B ─┼─ = ~30 min (longest task)
Task C ─┘
```

## Git Integration

Each agent gets a worktree:
```
project/
├── main/           # Your main code
├── .worktrees/
│   ├── agent-1/    # Refactoring work
│   ├── agent-2/    # Test writing
│   └── agent-3/    # Research notes
```

No conflicts. Each agent has full isolation.

## Supported Tools

- Claude Code
- Aider
- Codex CLI
- Any command-line AI tool

## Setup

```bash
# Install
npm install -g claude-squad

# Run
cd your-project
claude-squad
```

---

*Full documentation: [github.com/smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad)*
