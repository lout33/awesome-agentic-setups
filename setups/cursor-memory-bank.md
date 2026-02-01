# Cursor Memory Bank

> Persistent memory with VAN/PLAN/CREATIVE modes.

**Author:** [vanzan01](https://github.com/vanzan01)  
**Repo:** [vanzan01/cursor-memory-bank](https://github.com/vanzan01/cursor-memory-bank)  
**Stars:** 2,900+ | **Tool:** Cursor

## The Problem

Cursor forgets everything between sessions. Complex projects need persistent context.

## The Solution

A memory bank system with three operating modes:

### VAN Mode (Validate And Navigate)
**Purpose:** Quick fixes, small changes

- Fast context loading
- Minimal memory overhead
- For: bug fixes, typos, small features

### PLAN Mode
**Purpose:** Strategic thinking, architecture

- Full context loading
- Access to all memory files
- For: new features, refactors, design decisions

### CREATIVE Mode
**Purpose:** Exploration, experimentation

- Relaxed constraints
- More experimental suggestions
- For: prototyping, brainstorming, new ideas

## Memory Structure

```
memory-bank/
├── project-context.md    # What this project is
├── architecture.md       # How it's built
├── decisions.md          # Why we chose X over Y
├── current-task.md       # What we're doing now
├── learnings.md          # What we've discovered
└── mode-config.md        # Current mode settings
```

## Mode Switching

In Cursor chat:
```
Switch to PLAN mode - I need to design a new feature
Switch to VAN mode - just fix this bug
Switch to CREATIVE mode - let's explore options
```

## Why Modes Matter

Different tasks need different approaches:

| Task | Mode | Memory Load | Behavior |
|------|------|-------------|----------|
| Fix typo | VAN | Minimal | Fast, focused |
| New feature | PLAN | Full | Methodical, thorough |
| Prototype | CREATIVE | Medium | Exploratory, flexible |

## Key Files

### decisions.md
```markdown
# Architectural Decisions

## Database: PostgreSQL over MongoDB
- Date: 2025-01-15
- Reason: Need transactions, relational data
- Trade-off: Less flexible schema

## Auth: JWT over Sessions
- Date: 2025-01-16
- Reason: Stateless API, mobile support
- Trade-off: Can't revoke tokens instantly
```

### current-task.md
```markdown
# Current Task

## Goal
Implement user notifications

## Status
In progress - 60%

## Blockers
- Waiting for email service credentials

## Next Steps
1. Set up email templates
2. Add notification preferences
3. Test with real emails
```

## Setup

```bash
git clone https://github.com/vanzan01/cursor-memory-bank
cp -r memory-bank/ your-project/
```

Add to .cursorrules to load memory on start.

---

*Full documentation: [github.com/vanzan01/cursor-memory-bank](https://github.com/vanzan01/cursor-memory-bank)*
