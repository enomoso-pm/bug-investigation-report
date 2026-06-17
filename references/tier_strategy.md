# Tier Strategy — File Classification for Bug Investigation

This document provides heuristics for classifying files in a codebase into Tier 1, 2, or 3 based on their likely relevance to the bug under investigation.

## Why Tier Strategy Matters

Requesting too many files at once:
- Overwhelms the user (who has to upload/share them)
- Wastes context tokens on irrelevant code
- Delays the moment you can ask sharp follow-up questions

The Tier approach lets you start with the highest-yield files, form a partial hypothesis, and then expand only when needed.

## Tier Definitions

| Tier | Definition | Typical Count | When to Request |
|---|---|---|---|
| **Tier 1** | Core logic, definitely related | 5-8 files | Immediately after file list received |
| **Tier 2** | Peripheral, lifecycle, configuration | 4-6 files | After Tier 1 review |
| **Tier 3** | Reference, background, related services | As needed | Only if Tier 1+2 leave gaps |

## How to Classify

### Bug Type → Tier 1 Candidates

| Bug Type | Look For |
|---|---|
| State race condition | State management classes, event handlers, API call wrappers |
| UI not updating | View/component files, state subscriptions, observer patterns |
| Crash / null pointer | Entry-point handlers, initialization code, error paths |
| Network failure handling | HTTP client wrappers, retry logic, timeout configuration |
| Permission denied | Authentication middleware, permission checks, session management |
| Data corruption | Database access layers, serialization, transaction handling |
| Background processing | Lifecycle handlers, timer/scheduler code, background tasks |
| Concurrency issues | Mutex/lock usage, async/await patterns, queue implementations |
| Specific page error | The page file + its data sources + the API client |

### Universal Tier 1 Candidates

These are almost always relevant regardless of bug type:
- **Application entry point** (main.dart, index.js, App.tsx, AppDelegate.swift, MainActivity.kt)
- **Central state manager / provider** (the one used across screens)
- **API client / HTTP wrapper** (where all requests originate)
- **The specific page/screen where the bug manifests**

### Universal Tier 2 Candidates

Often needed but not always:
- **Configuration / constants files**
- **Splash / initialization screens**
- **Lifecycle handlers** (OS-specific files like AppDelegate.swift)
- **Models / data structures** (if data shape is in question)
- **Build configuration** (pubspec.yaml, package.json, etc.) — useful for plugin/library identification

### Universal Tier 3 Candidates

Background context, rarely critical:
- **Unrelated feature files** that happen to share base classes
- **Test files** (unless tests reveal the bug)
- **Documentation** in code (comments and README)
- **Backend / server-side code** (often only for context, since fix is usually in app)

## Request Pattern

After classifying, present like this:

```
Based on the bug description and code structure, I've identified these candidates:

**Tier 1 (must read)** — 7 files:
- `src/path/file_a.ext` — main entry, lifecycle
- `src/path/file_b.ext` — state management hub
- `src/path/file_c.ext` — API client
- `src/path/file_d.ext` — affected screen
- ... (rest)

**Tier 2 (likely needed)** — 5 files:
- `src/path/file_e.ext` — configuration
- ... (rest)

**Tier 3 (reference)** — as needed

Could you share the Tier 1 files first? I'll analyze those and then determine which Tier 2 files are most useful.
```

## Iteration After Tier 1

After reading Tier 1:

1. **State what you confirmed** — facts from the code
2. **State what's still unknown** — questions raised by Tier 1
3. **Request specific Tier 2 files** — chosen to answer the open questions

Avoid simply requesting "all Tier 2 files" — be specific about why each is needed.

## Tier-Less Requests (Skip Tier Strategy)

Sometimes the Tier strategy is overkill:
- Tiny codebase (≤ 30 files total) — just ask for everything relevant
- Bug clearly isolated to one file the user already pointed at — ask for that file directly
- You already have the file in context from earlier in the conversation

Use judgment.

## Common Mistakes

- ❌ Listing only Tier 1 candidates and not signaling the existence of Tier 2/3
- ❌ Requesting "all Tier 2 files" generically instead of choosing specific ones
- ❌ Insisting on Tier 1 / 2 / 3 framework for a trivial bug
- ❌ Not noting *why* each file is in the Tier (the user can't validate the choice)
