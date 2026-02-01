# The Agentic Startup

> Spec-driven development with parallel specialist agents.

**Author:** [rsmdt](https://github.com/rsmdt)  
**Repo:** [rsmdt/the-startup](https://github.com/rsmdt/the-startup)

## The Workflow

PRD → SDD → Implementation Plan → Code

Specs first. Always.

## Commands (10)

| Command | What it does |
|---------|--------------|
| `/start:specify` | Create PRD + SDD + Implementation Plan |
| `/start:implement` | Execute plan phase-by-phase |
| `/start:review` | Multi-agent code review |
| `/start:validate` | Quality check (Completeness, Consistency, Correctness) |
| `/start:document` | Generate/sync docs |
| `/start:analyze` | Discover patterns and business rules |
| `/start:refactor` | Improve code, preserve behavior |
| `/start:debug` | Conversational bug diagnosis |

## Agents (11 roles)

| Role | Focus |
|------|-------|
| Chief | Routes tasks, assesses complexity |
| Analyst | Requirements, prioritization |
| Architect | System design, security, simplification |
| Developer | API, components, domain modeling |
| Tester | Test execution, performance testing |
| DevOps | CI/CD, containers, monitoring |
| Meta Agent | Creates new agents |

## Structure

```
docs/
├── specs/[NNN]-[name]/  # PRD, SDD, implementation-plan
├── domain/              # Business rules
├── patterns/            # Technical patterns
└── interfaces/          # External integrations
CONSTITUTION.md          # Project governance
```

## Key Features

- **Parallel agents** - Multiple specialists work simultaneously
- **Quality gates** - DOR/DOD, validation before code
- **Drift detection** - Catches spec-implementation divergence
- **Auto-documentation** - Patterns captured automatically

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/rsmdt/the-startup/main/install.sh | sh
```

---

[github.com/rsmdt/the-startup](https://github.com/rsmdt/the-startup)
