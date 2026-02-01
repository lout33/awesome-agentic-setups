# Devin.cursorrules

> Turn Cursor into 90% of Devin with rules alone.

**Author:** [grapeot](https://github.com/grapeot)  
**Repo:** [grapeot/devin.cursorrules](https://github.com/grapeot/devin.cursorrules)  
**Stars:** 5,900+ | **Tool:** Cursor

## The Claim

Devin costs $500/month. These rules give you 90% of the functionality for free (with Cursor).

## What Makes Devin Special

Devin isn't just autocomplete. It:
- Plans before coding
- Breaks tasks into steps
- Validates its own work
- Iterates until correct

## The Rules

These .cursorrules encode Devin-like behavior:

### Planning First
```
Before writing any code:
1. Understand the full requirement
2. Break into subtasks
3. Identify dependencies
4. Estimate complexity
5. Only then start coding
```

### Self-Validation
```
After writing code:
1. Review for obvious errors
2. Check edge cases
3. Verify it compiles/runs
4. Test the happy path
5. Fix issues before presenting
```

### Iteration Loop
```
If something doesn't work:
1. Diagnose the issue
2. Form a hypothesis
3. Make targeted fix
4. Re-validate
5. Repeat until working
```

### Context Awareness
```
Before making changes:
1. Understand existing patterns
2. Check related files
3. Respect conventions
4. Don't break working code
```

## Key Insight

Devin's "intelligence" is mostly methodology. It's systematic, not magical. These rules force Cursor to be systematic too.

## What You Get

- Cursor plans before coding
- Cursor validates its own work
- Cursor iterates on failures
- Cursor respects your codebase

## What You Don't Get

- Browser automation
- Long-running background tasks
- Memory across sessions
- Multi-file orchestration (fully)

## Setup

```bash
# Clone to your project
curl -o .cursorrules https://raw.githubusercontent.com/grapeot/devin.cursorrules/main/.cursorrules
```

Or copy to `~/.cursor/rules/devin.mdc` for global use.

## Pair With

- cursor-memory-bank for persistence
- agentic-cursorrules for multi-agent

---

*Full rules: [github.com/grapeot/devin.cursorrules](https://github.com/grapeot/devin.cursorrules)*
