# Dimillian's Setup

> Personal Claude Code setup for iOS development (Ice Cubes dev).

**Author:** [Dimillian](https://github.com/Dimillian)  
**Repo:** [Dimillian/Claude](https://github.com/Dimillian/Claude)

## Structure

```
/agents/
├── project-orchestrator.md      # Master coordinator
├── swiftui-architect.md         # iOS/macOS development
├── backend-api-architect.md     # API design
├── nextjs-project-bootstrapper.md # Web frontend
├── qa-test-engineer.md          # Testing
├── security-audit-specialist.md # Security audits
└── code-refactoring-architect.md # Code cleanup
```

## SwiftUI Philosophy

**Anti-MVVM. Pure vanilla SwiftUI.**

- No ViewModels, no unnecessary abstractions
- `@Observable` for shared business logic
- `@State` for local, `@Binding` for two-way
- Small business logic allowed in view extensions
- `.task` modifier for async (not `.onAppear`)
- Small, focused, independent views

## Agent Pattern

```yaml
---
name: agent-name
description: When to use + examples
color: green
---
[System prompt]
```

## Orchestrator Flow

```
User request → Orchestrator
├── nextjs-project-bootstrapper → Frontend
├── backend-api-architect → API
├── security-audit-specialist → Review
└── qa-test-engineer → Tests
```

Sequential (backend before frontend) + parallel (security while testing).

## iOS 18/26 Modern APIs

- Liquid Glass effects
- Availability checks required (`@available`)
- Apple documentation as source of truth
- No UIKit unless necessary

---

[github.com/Dimillian/Claude](https://github.com/Dimillian/Claude)
