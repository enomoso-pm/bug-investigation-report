# Self-Review Guide — Senior Engineer Mode

This document is the checklist for Phase 6's senior engineer self-review.

## When to Use

After identifying a root cause and proposing a fix, but **before** producing the final report.

**Always initiate this proactively.** Do not wait for the user to ask. Frame it as:

> "Let me senior-engineer this proposal and check for edge cases before we finalize. I want to make sure the fix actually holds up."

## Self-Review Checklist

Work through these questions honestly. The goal is to find real defects, not to manufacture concerns.

### 1. Race Conditions & Ordering

- Does the fix introduce any new ordering assumptions?
- What happens if two trigger events fire simultaneously?
- What happens if the trigger fires while the fix is mid-execution?
- Is the order of state updates vs API calls correct?

### 2. Error Handling

- What happens if the underlying API call fails?
- What happens on network timeout?
- What happens on authentication failure (401 / 403)?
- What happens on server errors (4xx / 5xx)?
- Is there a retry strategy? Is it idempotent?

### 3. State Management

- When is the in-memory state updated relative to the API call?
- Optimistic (update before response) vs Pessimistic (update after response)?
- What happens to state if the API call fails?
- Is there explicit rollback, or is state simply preserved?
- Can the state get stuck in an inconsistent intermediate?

### 4. Lifecycle & Concurrency

- What happens on app background → foreground transition?
- What happens on app force-quit / crash mid-fix?
- What happens if multiple instances of the trigger fire?
- Does the fix have any platform-specific behavior (iOS vs Android, browser vs native)?

### 5. Coverage Gaps

- Does the fix cover ALL trigger paths, or just one?
- For example: does it cover user-initiated AND system-initiated triggers?
- Does it cover all relevant entry points?
- **If the most common usage pattern isn't covered, the fix is incomplete.**

### 6. Interactions with Existing Code

- Does the fix interact with existing locks, mutexes, or dedup logic?
- Are there existing checks (like an early-return condition) that could mask the fix?
- Does the fix invalidate any existing assumptions?

### 7. Testing & Verification

- How will the fix be verified?
- Is the bug actually reproducible in a test environment?
- If not, what proxy can we use to validate the fix?
- Does verification require on-site / real-device testing?

### 8. Side Effects

- Does the fix introduce additional API calls?
- Does the fix affect performance / UX (latency, flicker, perceived slowness)?
- Does the fix have data integrity implications (orphan records, double records)?
- Does the fix affect logging / analytics?

### 9. Long-term Architectural Concerns

- Does the fix paper over a deeper architectural issue?
- Is this fix sustainable, or will it accumulate technical debt?
- Should a separate, longer-term redesign be proposed alongside?

### 10. Reproducibility for Future Bugs

- If a similar bug appears later, will the team be able to investigate it the same way?
- Are there logs / monitoring hooks that should be added?

## Categorization of Findings

After running the checklist, categorize each finding:

| Category | Definition | Action |
|---|---|---|
| **Must-fix** | The fix doesn't actually fix the bug, or breaks something else | Block the fix until resolved |
| **Should-discuss** | A real concern but might be acceptable depending on stakeholder priorities | Surface in Q&A or as a separate decision point |
| **Out-of-scope** | Not directly related to this bug; could be addressed later | Note for long-term architectural section |
| **Theoretical only** | Possible in extreme edge cases but practically negligible | Don't mention unless asked |

## Anti-Pattern: Perfection Mode

A failure mode is to call every theoretical concern "critical" or "fatal". This wastes stakeholder time and makes the analysis seem unreliable.

**Signs you're in perfection mode**:
- Listing 10+ "critical" issues
- Each issue requires a sweeping redesign to fix
- The user's response is "really? all of those?"
- You find yourself proposing complete rewrites for minor bugs

**Recalibration**:
- Re-read each "critical" finding
- Ask: "Would a senior engineer at a competent shop actually block release for this?"
- If no, downgrade to "should-discuss" or "theoretical only"
- Aim for at most 1-2 "must-fix" findings in a typical investigation

## When to Acknowledge a Better Alternative

If the user has another engineer's proposal that's better than yours, say so explicitly. Don't promote your own design just because you spent time on it.

Phrases that work:
- "Honestly, [engineer's name]'s approach is cleaner here because..."
- "I was over-engineering. Their targeted fix avoids these complications."
- "My approach has a structural flaw I missed. Theirs handles it correctly."

This builds credibility. Defending a flawed proposal does not.

## When to Acknowledge a Gap in Your Own Self-Review

If a stakeholder later points out something you missed in self-review, own it directly:

> "Good catch. I missed this because [reason]. You're right that [gap] needs to be addressed."

Do not try to retrofit your earlier analysis to claim you "almost" caught it.

## Output Format

After self-review, produce a structured summary:

```
## Self-Review Findings

### Must-fix
- [Issue with file/line reference]
- ...

### Should-discuss
- [Tradeoff that requires stakeholder input]
- ...

### Out-of-scope
- [Issue for long-term consideration]
- ...

### Conclusion
[1-2 sentences on whether the proposal is sound, conditionally sound, or needs rework]
```
