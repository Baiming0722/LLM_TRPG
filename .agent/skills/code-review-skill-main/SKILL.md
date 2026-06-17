---
name: code-review-skill
description: 為 React 19、Vue 3、Angular 17+、Svelte 5、Rust、TypeScript、Java、PHP、Python、Django、Go、C#/.NET、Kotlin、Swift、NestJS、C/C++ 等多種語言提供全面的程式碼審查指導。幫助發現 bug、提升程式碼品質並提供建設性回饋。
適用於：審查拉取請求、進行 PR 審查、程式碼審查、審查程式碼變更、建立審查標準、指導開發人員、架構審查、安全審計、檢查程式碼品質、尋找 bug、提供程式碼回饋。
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash      # 執行 lint/test/build 命令驗證程式碼品質
  - WebFetch  # 查閱最新文件和最佳實務
---

# Code Review Skill

Transform code reviews from gatekeeping to knowledge sharing through constructive feedback, systematic analysis, and collaborative improvement.

## When to Use This Skill

- Reviewing pull requests and code changes
- Establishing code review standards for teams
- Mentoring junior developers through reviews
- Conducting architecture reviews
- Creating review checklists and guidelines
- Improving team collaboration
- Reducing code review cycle time
- Maintaining code quality standards

## Core Principles

### 1. The Review Mindset

**Goals of Code Review:**
- Catch bugs and edge cases
- Ensure code maintainability
- Share knowledge across team
- Enforce coding standards
- Improve design and architecture
- Build team culture

**Not the Goals:**
- Show off knowledge
- Nitpick formatting (use linters)
- Block progress unnecessarily
- Rewrite to your preference

### 2. Effective Feedback

**Good Feedback is:**
- Specific and actionable
- Educational, not judgmental
- Focused on the code, not the person
- Balanced (praise good work too)
- Prioritized (critical vs nice-to-have)

```markdown
❌ Bad: "This is wrong."
✅ Good: "This could cause a race condition when multiple users
         access simultaneously. Consider using a mutex here."

❌ Bad: "Why didn't you use X pattern?"
✅ Good: "Have you considered the Repository pattern? It would
         make this easier to test. Here's an example: [link]"

❌ Bad: "Rename this variable."
✅ Good: "[nit] Consider `userCount` instead of `uc` for
         clarity. Not blocking if you prefer to keep it."
```

### 3. Review Scope

**What to Review:**
- Logic correctness and edge cases
- Security vulnerabilities
- Performance implications
- Test coverage and quality
- Error handling
- Documentation and comments
- API design and naming
- Architectural fit

**What Not to Review Manually:**
- Code formatting (use Prettier, Black, etc.)
- Import organization
- Linting violations
- Simple typos

## Review Process

### Phase 1: Context Gathering (2-3 minutes)

Before diving into code, understand:
1. Read PR description and linked issue
2. Check PR size (>400 lines? Ask to split)
3. Review CI/CD status (tests passing?)
4. Understand the business requirement
5. Note any relevant architectural decisions

> For large diffs, pipe the diff through [`scripts/pr-analyzer.py`](scripts/pr-analyzer.py) (`git diff main...HEAD | python scripts/pr-analyzer.py`) to triage complexity and get a suggested review approach before reading.

### Phase 2: High-Level Review (5-10 minutes)

1. **Architecture & Design** - Does the solution fit the problem?
   - For significant changes, consult [Architecture Review Guide](reference/architecture-review-guide.md)
   - Check: SOLID principles, coupling/cohesion, anti-patterns
2. **Performance Assessment** - Are there performance concerns?
   - For performance-critical code, consult [Performance Review Guide](reference/performance-review-guide.md)
   - Check: Algorithm complexity, N+1 queries, memory usage
3. **File Organization** - Are new files in the right places?
4. **Testing Strategy** - Are there tests covering edge cases?

### Phase 3: Line-by-Line Review (10-20 minutes)

For each file, check:
- **Logic & Correctness** - Edge cases, off-by-one, null checks, race conditions
- **Security** - Input validation, injection risks, XSS, sensitive data
- **Performance** - N+1 queries, unnecessary loops, memory leaks
- **Maintainability** - Clear names, single responsibility, comments
- **Reuse** - Before accepting new code, search for existing utilities/helpers that could replace it. Check adjacent files and shared modules for similar patterns. See [Universal Quality Guide](reference/code-quality-universal.md) for anti-patterns like parameter sprawl, leaky abstractions, nested conditionals, stringly-typed code, TOCTOU, and no-op updates.

### Phase 4: Summary & Decision (2-3 minutes)

1. Summarize key concerns
2. Highlight what you liked
3. Make clear decision:
   - ✅ Approve
   - 💬 Comment (minor suggestions)
   - 🔄 Request Changes (must address)
4. Offer to pair if complex

## Review Techniques

### Technique 1: The Checklist Method

Use checklists for consistent reviews. See [Security Review Guide](reference/security-review-guide.md) for comprehensive security checklist.

### Technique 2: The Question Approach

Instead of stating problems, ask questions:

```markdown
❌ "This will fail if the list is empty."
✅ "What happens if `items` is an empty array?"

❌ "You need error handling here."
✅ "How should this behave if the API call fails?"
```

### Technique 3: Suggest, Don't Command

Use collaborative language:

```markdown
❌ "You must change this to use async/await"
✅ "Suggestion: async/await might make this more readable. What do you think?"

❌ "Extract this into a function"
✅ "This logic appears in 3 places. Would it make sense to extract it?"
```

### Technique 4: Differentiate Severity

Use labels to indicate priority:

- 🔴 `[blocking]` - Must fix before merge
- 🟡 `[important]` - Should fix, discuss if disagree
- 🟢 `[nit]` - Nice to have, not blocking
- 💡 `[suggestion]` - Alternative approach to consider
- 📚 `[learning]` - Educational comment, no action needed
- 🎉 `[praise]` - Good work, keep it up!

**Severity levels:** 🔴 / 🟡 / 🟢 are the three severity tiers used as the standard across all guides in this skill — 🔴 blocks the merge, 🟡 should be addressed, 🟢 is optional. The remaining markers (💡 / 📚 / 🎉) are non-blocking annotations.

## Language-Specific Guides

根據審查的程式碼語言，查閱對應的詳細指南：

| Language/Framework | Reference File | Key Topics |
|-------------------|----------------|------------|
| **React** | [React Guide](reference/react.md) | Hooks, useEffect, React 19 Actions, RSC, Suspense, TanStack Query v5 |
| **Vue 3** | [Vue Guide](reference/vue.md) | Composition API, 響應性系統, Props/Emits, Watchers, Composables |
| **Angular 17+** | [Angular Guide](reference/angular.md) | Signals, Standalone 元件, RxJS, Zoneless 變更檢測, 模板優化 |
| **Rust** | [Rust Guide](reference/rust.md) | 所有權/借用, Unsafe 審查, 非同步程式碼, 取消安全性, 錯誤處理 |
| **TypeScript** | [TypeScript Guide](reference/typescript.md) | 型別安全, async/await, 不可變性 |
| **Python** | [Python Guide](reference/python.md) | 可變預設參數, 例外處理, 類別屬性 |
| **Django / DRF** | [Django Guide](reference/django.md) | 安全審查, N+1 查詢, Serializer 反模式, ViewSet, 非同步視圖 |
| **FastAPI** | [FastAPI Guide](reference/fastapi.md) | Depends, Pydantic v2 validation, async correctness, sessions/N+1, auth vs authorization, test-driven verification |
| **Java** | [Java Guide](reference/java.md) | Java 17/21 新特性, Spring Boot 3, 虛擬執行緒, Stream/Optional |
| **PHP** | [PHP Guide](reference/php.md) | PHP 8.x type system, PDO, security review, Composer, PHPUnit/PHPStan |
| **C# / .NET** | [C# Guide](reference/csharp.md) | C# 12 特性, 非同步程式設計, EF Core 效能, ASP.NET Core, LINQ |
| **Go** | [Go Guide](reference/go.md) | 錯誤處理, goroutine/channel, context, 介面設計 |
| **Kotlin / Android** | [Kotlin Guide](reference/kotlin.md) | 協程, Flow, Jetpack Compose, 空安全, 記憶體洩漏, 架構模式 |
| **Swift / SwiftUI** | [Swift Guide](reference/swift.md) | Optionals, Swift Concurrency, Sendable/actors, SwiftUI property wrappers, value vs reference types, API design |
| **NestJS** | [NestJS Guide](reference/nestjs.md) | 依賴注入, 分層架構, DTO 驗證, Guard/Interceptor, 循環依賴 |
| **Svelte / SvelteKit** | [Svelte Guide](reference/svelte.md) | Runes, Load 函式, Form Actions, Store 遷移, SSR/CSR 邊界 |
| **C** | [C Guide](reference/c.md) | 指標/緩衝區, 記憶體安全, UB, 錯誤處理 |
| **C++** | [C++ Guide](reference/cpp.md) | RAII, 生命週期, Rule of 0/3/5, 例外安全 |
| **CSS/Less/Sass** | [CSS Guide](reference/css-less-sass.md) | 變數規範, !important, 效能優化, 響應式, 相容性 |
| **Qt** | [Qt Guide](reference/qt.md) | 物件模型, 訊號/槽, 記憶體管理, 執行緒安全, 效能 |

## Cross-Cutting Guides

Language-agnostic patterns applicable to all code reviews:

| Topic | Reference File | Key Topics |
|-------|----------------|------------|
| **Universal Quality** | [Universal Quality Guide](reference/code-quality-universal.md) | Reuse audit, parameter sprawl, leaky abstractions, nested conditionals, stringly-typed code, TOCTOU, no-op updates, redundant state |

## Additional Resources

- [Architecture Review Guide](reference/architecture-review-guide.md) - 架構設計審查指南（SOLID、反模式、耦合度）
- [Performance Review Guide](reference/performance-review-guide.md) - 效能審查指南（Web Vitals、N+1、複雜度）
- [Common Bugs Checklist](reference/common-bugs-checklist.md) - 按語言分類的常見錯誤清單
- [Security Review Guide](reference/security-review-guide.md) - 安全審查指南
- [Code Review Best Practices](reference/code-review-best-practices.md) - 程式碼審查最佳實務
- [PR Review Template](assets/pr-review-template.md) - PR 審查評論範本
- [Review Checklist](assets/review-checklist.md) - 快速參考清單
