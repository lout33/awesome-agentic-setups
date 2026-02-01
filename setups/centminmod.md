# Memory Bank System

> Persistent memory across Claude Code sessions using markdown files.

**Author:** [centminmod](https://github.com/centminmod)  
**Repo:** [centminmod/claude-code-memory-bank](https://github.com/centminmod/claude-code-memory-bank)  
**Stars:** 1,760+ | **Tool:** Claude Code

## The Problem

Claude Code doesn't remember context between sessions. You lose project understanding, decisions made, and progress every time you restart.

## The Solution

A structured memory system using markdown files that Claude reads at session start:

```
memory-bank/
├── projectbrief.md      # Core requirements and goals
├── productContext.md    # Why this exists, problems solved
├── activeContext.md     # Current focus, recent changes
├── systemPatterns.md    # Architecture decisions
├── techContext.md       # Stack, dependencies, setup
├── progress.md          # What works, what's left
└── .clinerules          # How Claude should use these
```

## How It Works

1. **Session Start:** Claude reads all memory files
2. **During Work:** Updates activeContext.md and progress.md
3. **Session End:** Commits context for next session

## Key Files

**projectbrief.md** - The anchor. Everything else builds on this:
- Core requirements
- Goals and non-goals
- Success criteria

**activeContext.md** - The working memory:
- What you're currently doing
- Recent decisions
- Next steps

**progress.md** - The changelog:
- What's done
- What's blocked
- What's next

## Why It Works

- Memory persists in files, not in Claude's context
- Each session starts with full project understanding
- Decisions don't get lost or repeated
- Works across different machines/sessions

## Setup

```bash
git clone https://github.com/centminmod/claude-code-memory-bank
cp -r memory-bank/ your-project/
```

Then tell Claude to read the memory bank at session start.

---

*Full documentation: [github.com/centminmod/claude-code-memory-bank](https://github.com/centminmod/claude-code-memory-bank)*
