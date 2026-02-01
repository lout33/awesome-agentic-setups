# Planning With Files (Manus-Style)

> Persistent markdown planning for complex multi-step tasks.

**Author:** [OthmanAdi](https://github.com/OthmanAdi)  
**Repo:** [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)  
**Stars:** 11,500+ | **Tool:** Claude Code

## The Problem

Complex tasks need structure. Without planning files, Claude:
- Loses track of multi-step processes
- Forgets findings mid-task
- Can't show progress to users

## The Solution

Three markdown files that persist throughout the task:

```
project/
├── task_plan.md      # What to do, step by step
├── findings.md       # What we've learned
└── progress.md       # What's done, what's next
```

## How It Works

### task_plan.md
The roadmap. Created at task start, updated as understanding grows.

```markdown
# Task: Implement user authentication

## Steps
1. [ ] Research existing auth patterns in codebase
2. [ ] Design database schema for users
3. [ ] Implement registration endpoint
4. [ ] Implement login endpoint
5. [ ] Add session management
6. [ ] Write tests

## Constraints
- Use existing ORM
- Follow current API patterns
```

### findings.md
The knowledge base. Discoveries during research/implementation.

```markdown
# Findings

## Codebase Patterns
- Auth middleware in `src/middleware/auth.ts`
- Users table already exists with basic fields
- JWT library already installed

## Decisions
- Using bcrypt for password hashing (already in deps)
- Sessions stored in Redis (existing setup)
```

### progress.md
The status tracker. Real-time state of the task.

```markdown
# Progress

## Completed
- [x] Research existing auth patterns
- [x] Design database schema

## In Progress
- [ ] Implement registration endpoint (50%)

## Blocked
- None

## Next
- Implement login endpoint
```

## When To Use

Claude activates this pattern when:
- Task requires >5 tool calls
- Research projects
- Multi-file refactors
- Any task where losing context = disaster

## Key Insight

**Files are memory.** Claude's context window is limited. These files extend memory across the entire task lifecycle.

## Setup

Add to your CLAUDE.md or skills:

```markdown
For complex tasks (>5 steps), create:
- task_plan.md: Step-by-step plan
- findings.md: Discoveries and decisions
- progress.md: Current status

Update these files as you work.
```

---

*Full documentation: [github.com/OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)*
