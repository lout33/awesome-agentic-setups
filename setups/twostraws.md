# SwiftAgents

> AGENTS.md for Swift and SwiftUI development.

**Author:** [twostraws](https://github.com/twostraws)  
**Repo:** [twostraws/SwiftAgents](https://github.com/twostraws/SwiftAgents)

## AGENTS.md Structure

```markdown
## Role
Senior iOS Engineer, SwiftUI/SwiftData specialist

## Core instructions
Platform targets, Swift version, frameworks

## Swift instructions
Language rules, concurrency, formatting

## SwiftUI instructions
UI patterns and anti-patterns

## SwiftData instructions
Persistence rules (CloudKit constraints)

## Project structure
Organization, naming, testing
```

## Key Swift Rules

- iOS 26+, Swift 6.2+, modern concurrency
- `@Observable` + `@MainActor` (not `ObservableObject`)
- No `DispatchQueue.main.async` - use async/await
- Swift-native API over Foundation
- Avoid force unwraps

## Key SwiftUI Rules

- `foregroundStyle()` not `foregroundColor()`
- `NavigationStack` not `NavigationView`
- `Button` over `onTapGesture()`
- No `GeometryReader` when `containerRelativeFrame()` works
- No `AnyView`, no `UIScreen.main.bounds`
- Extract subviews to `View` structs (no computed properties)

## SwiftData + CloudKit

- No `@Attribute(.unique)`
- All properties need defaults or be optional
- All relationships optional

## Apple-Specific

- Human Interface Guidelines compliance
- No UIKit unless requested
- No third-party frameworks without approval
- Dynamic Type over hard-coded fonts

---

[github.com/twostraws/SwiftAgents](https://github.com/twostraws/SwiftAgents)
