# Life Assistant Setup

Claude Code as a life operating system.

## The Core Files

```
AGENTS.md       # Who I am, who agent is, how we work (stable)
NOW.md          # Current state, tasks, memory log (dynamic)
IDEAS.md        # Brain dump
LOG_ARCHIVE.md  # Old logs moved here
```

Agent reads these at session start. Knows my patterns. Calls me out when I drift.

## Folder Structure

```
~/.claude/
├── skills/      # Research tools (perplexity, gemini, ask-ai)
├── commands/    # /start-day, /end-day, /discover-me
└── scripts/     # Morning/night reminder popups
```

## Daily Commands

| Command | Purpose |
|---------|---------|
| `/start-day` | Set MIT (Most Important Task) |
| `/end-day` | Review wins, plan tomorrow |
| `/discover-me` | Deep self-reflection session |

## Automation

- **9am popup** reminds me to run /start-day
- **11pm popup** reminds me to end day and sleep
- **Pomodoro logs** so agent knows what I actually worked on
- **Screen watcher** captures screenshots every 5 min, Gemini analyzes what I worked on

## Why It Works

Agent knows me. Not just tasks, but patterns. When I procrastinate, it quotes my own words back:

```
Me: Maybe I should redesign the landing page first

Agent: Your MIT is "ship feature X". You wrote yesterday:
       "Stop polishing, ship ugly first."
```

---

[github.com/lout33/claude_life_assistant](https://github.com/lout33/claude_life_assistant)
