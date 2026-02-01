# Claude Code Complete Guide

> Everything you need to know about Claude Code in one place.

**Author:** [zebbern](https://github.com/zebbern)  
**Repo:** [zebbern/claude-code-guide](https://github.com/zebbern/claude-code-guide)

## Structure

```
skills/              # 30 security/pentest skills
Guide On CLAUDE.md/  # How to write CLAUDE.md
Official Claude Releases/  # Daily changelogs
```

## Memory Hierarchy (4 levels)

| Level | Location | Scope |
|-------|----------|-------|
| Enterprise | `/Library/Application Support/ClaudeCode/CLAUDE.md` | Org-wide |
| Project | `./CLAUDE.md` | Team, via git |
| User | `~/.claude/CLAUDE.md` | Personal, all projects |
| Local | `./CLAUDE.local.md` | Personal, current project |

## Skills (30 security-focused)

Pentest and bug bounty focused:
- `sql-injection-testing`, `xss-html-injection`, `idor-testing`
- `api-fuzzing-bug-bounty`, `aws-penetration-testing`
- `linux-privilege-escalation`, `windows-privilege-escalation`
- `metasploit-framework`, `burp-suite-testing`
- `active-directory-attacks`, `red-team-tools`

## Thinking Modes

Token usage low → high:
```
think → think hard → think harder → ultrathink
```

## Shortcuts

- `!` = Bash mode
- `@` = File autocomplete
- `#` = Memory shortcut
- `/` = Commands/skills

## CI/CD Patterns

```bash
# PR Review
gh pr diff "$PR" | claude -p "Review for bugs/security" --allowedTools ""

# Issue Triage
gh issue view "$ISSUE" | claude -p "Suggest labels" --allowedTools ""
```

---

[github.com/zebbern/claude-code-guide](https://github.com/zebbern/claude-code-guide)
