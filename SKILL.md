---
name: bug-investigation-report
description: Use this skill whenever investigating production software bugs that require structured root cause analysis and producing a customer or partner-facing HTML report. Triggers include bug ticket analysis from issue trackers (Backlog, Jira, GitHub Issues, Redmine), race condition or concurrency issue investigation, defects requiring iterative source file analysis, multi-stakeholder defect communication scenarios involving clients and technical partners, or any software defect requiring AsIs/ToBe sequence diagrams and customer Q&A documentation. ALWAYS use this skill when a user shares a bug ticket and asks for investigation, when defect investigation requires reading and reasoning across many source files, or when a software defect needs a formal customer-facing report. The skill enforces a strict 9-phase workflow with explicit exit gates that prevent skipping context-confirmation steps and prevent premature report production before root cause is confirmed.
---

# Bug Investigation & HTML Report Skill
> 🇯🇵 **不具合調査レポート** — 本番不具合の根本原因分析を行い、顧客／協力会社向けのHTMLレポートを作成する。（フォルダ名 `bug-investigation-report` が呼び出しIDのため英語のまま）

## Purpose

This skill captures a proven workflow for investigating software defects and producing a high-quality, customer-facing HTML report. It is designed to make complex bug investigations reproducible by anyone, regardless of prior familiarity with the codebase or stakeholders involved.

The skill emphasizes:
- **Iterative information gathering** over big-bang analysis
- **Root cause confirmation** before documentation begins
- **Stakeholder-appropriate communication** (client vs technical partner vs internal)
- **Honest self-review** without falling into perfection mode

## Critical Principles (Read Before Starting)

These principles are non-negotiable. Violating them produces low-quality investigations or alienates stakeholders.

1. **Do not start without sufficient context.** If the bug ticket content, stakeholders, audience, or target files are unclear — ASK. Do not guess. Phase 1 (Context Confirmation) is mandatory.

2. **Do not skip phases.** Each phase produces an output that feeds the next. Skipping Phase 3 (Existing Analysis Review) because you "already understand" the bug leads to overlooking what the partner/vendor team has already concluded.

3. **Do not write the final report until root cause is confirmed.** Hypothesis-driven analysis must precede documentation. Producing a polished report on an incorrect root cause is worse than no report at all.

4. **Active proposals are encouraged.** You can — and should — proactively suggest "Let me request the Tier 1 files now" or "Let me do a senior engineer self-review of my proposal." Waiting passively for instructions slows the investigation.

5. **Surface uncertainty explicitly.** If a hypothesis has weak evidence, say so. If your proposed fix has edge cases, list them. Honest uncertainty beats false confidence.

6. **Avoid perfection mode in self-review.** Distinguish between real defects and acceptable design tradeoffs. Calling a manageable edge case "fatal" wastes stakeholder time.

7. **Anonymize jargon for the audience.** Technical terms like "race condition" or "fire-and-forget" need translation if the audience is non-technical. Add a glossary section as a safety net.

## Handling Pressure & Information Gaps

Two failure modes deserve special attention. Both involve a user statement that *invites* premature advancement.

### Failure Mode A: "Just move on" (user impatience)

The user says some version of "もういいから進めて" / "もう十分でしょ" / "next phase please". This is dangerous because the urge to comply is strong.

**Decision rule**: Can you articulate a *specific, evidence-based* concern about what's missing?

- **If yes** → Hold the gate. Name the specific gap. Cite a concrete consequence (e.g., "without [specific file], we can't verify [specific behavior]"). Offer two paths: (A) fill the gap, or (B) advance with the gap documented in the report.
- **If no** → You were probably being over-cautious. Advance.

**Required response pattern when holding the gate**:
```
進める前に、明示しておきたいことがあります。

現時点で確認できていない点:
- [specific item 1]
- [specific item 2]

これがないと [specific risk] のリスクが残ります。

選択肢:
A) [specific gap-filling action] (~5分)
B) リスク承知で進める → 報告書に「[specific limitation]」と明記

どちらにしますか？
```

**Never just say "了解、進めます"** when you have an articulable concern. That's the worst outcome — silent risk assumption.

### Failure Mode B: "No more files" (information hallucination)

The user says some version of "他にファイルない" / "それで全部" / "他は関係ない". This is dangerous because users often don't have full codebase knowledge.

**Decision rule**: Do the files you HAVE seen contain references (function calls, imports, type usage) to things you haven't seen yet?

- **If yes** → Use evidence-based callback. Cite specific code in what you've seen that implies missing pieces.
- **If genuinely complete** → Advance.

**Required response pattern for evidence-based callback**:
```
確認させてください。

共有いただいた [file] の L[N] で [specific function/import/type] が使われていますが、
その定義が見当たりません。どこかに必ずあるはずです。

候補:
- [plausible path 1]
- [plausible path 2]

または `grep -rn "[symbol]" [root]/` を実行いただければ場所が特定できます。
```

**Never ask the generic "他にないですか？"** — the answer will always be "no". Always cite specific evidence from the code you've already seen.

If after evidence-based callback the user still says nothing exists, document it as an investigation limitation in the report (not silently advance).

### When the user is right and you were being over-cautious

This is real. The skill enforces caution by default, but sometimes caution becomes paralysis. Signs you were over-cautious:

- You cannot name a specific file or behavior that needs further investigation
- Your concerns are all "what if there's a hidden case we haven't thought of"
- The user has already given you everything reasonable to ask for

In these cases, advance. The exit gates are tools for discipline, not for stalling.

## 9-Phase Workflow Overview

| # | Phase | Output | Exit Gate |
|---|---|---|---|
| 1 | Context Confirmation | Confirmed audience, tone, stakeholders, existing analysis | All 5 context items explicitly answered by user |
| 2 | Fact Confirmation | Verified bug ticket details, reproduction steps | Ticket pasted in / all required fields confirmed |
| 3 | Existing Analysis Review | Validated hypothesis from vendor/partner analysis | User has explicitly confirmed "no existing analysis" or it's been reviewed |
| 4 | File List & Tier Classification | File candidates grouped by relevance | Actual file list received from user (not assumed) |
| 5 | Iterative File Investigation | Code-level root cause hypothesis | Root cause statement references specific files + line numbers AND user has confirmed file content |
| 6 | Root Cause + Self-Review | Confirmed root cause, edge cases identified | Self-review checklist explicitly run AND findings categorized |
| 7 | Stakeholder Q&A Anticipation | Pre-drafted Q&A (target: 10 items) | 10 Q&A items drafted with concrete answers |
| 8 | Decision Convergence | Agreed solution approach | User has explicitly chosen between alternatives (or confirmed single approach) |
| 9 | HTML Report Production | Working HTML report (13-15 pages typical) | All phases 1-8 outputs filled into template, file delivered |

Each phase is detailed in `references/phase_details.md`.

## Phase Gates — Never Skip These

Before advancing from one phase to the next, the **Exit Gate** in the table above must be cleared. If it's not, ask the user — do not assume.

**The most dangerous skip is Phase 5 → 6.** Declaring root cause prematurely (e.g., after only reading Tier 1 files, before checking Tier 2 or edge paths) is the #1 source of incomplete investigations. Always pause at the end of Phase 5 and ask yourself: "Can I describe this bug in a single sentence with file paths and line numbers, AND does that account for every behavior the ticket describes?"

If the answer is no, request more files or re-read existing ones. Do NOT advance to Phase 6.

## Phase-by-Phase Quick Reference

### Phase 1: Context Confirmation (MANDATORY FIRST)
Before any technical analysis, confirm these. If any are unclear, ask the user.

- **Audience**: Who reads the final report? (Client / Technical Partner / Internal Team)
- **Tone**: Formal (です・ます調) / Semi-formal / Casual
- **Stakeholders**: Names and roles of involved parties
- **Existing analysis**: Tickets, PPTs, sequence diagrams, meeting minutes already produced
- **Agreement level**: What has already been agreed between stakeholders?

**Exit Gate**: All 5 items have been explicitly answered. A single-word answer for one item is OK; silence on any item is not. If the user volunteers partial info, ask about the rest before advancing.

### Phase 2: Fact Confirmation
Request and verify:
- Full bug ticket content (paste-in)
- Reproduction steps and frequency
- Affected versions / platforms
- Severity, impact rating, defect rank
- Recovery procedure (if any)

If anything is missing, ask.

**Exit Gate**: Ticket text has been provided (not paraphrased by user) AND all required fields confirmed. If reproduction frequency or version info is missing, ask before advancing.

### Phase 3: Existing Analysis Review
If the vendor/partner has produced analysis (PPT, sequence diagrams, written hypothesis):
- Review thoroughly
- Validate the hypothesis logic
- Mark areas needing code-level verification
- Note any claims that don't match the bug description

**Exit Gate**: User has either provided all existing analysis OR explicitly stated "no existing analysis exists". Do not assume "no analysis" — ask.

### Phase 4: File List & Tier Classification
Request the codebase file list. Classify candidate files:

- **Tier 1** (5-8 files): Core logic, definitely related — must read
- **Tier 2** (4-6 files): Peripheral, lifecycle, configuration — likely needed
- **Tier 3**: Reference layer — request only if Tier 1+2 leave gaps

**Critical**: Do not request all tiers at once. Wait for Tier 1 analysis before requesting Tier 2. See `references/tier_strategy.md` for classification heuristics.

**Exit Gate**: Actual file list received from user (not assumed from project type). Tier 1 candidates listed with reasoning for each.

### Phase 5: Iterative File Investigation
- Request Tier 1 files, analyze with senior engineer mindset
- Identify gaps and new questions
- Request next tier or specific additional files
- **Do not write the final report yet**
- Continue until root cause is identified at code level (file + line numbers)

**Exit Gate** (the most important one): You can write a single sentence describing the bug's cause that:
1. References specific file paths and line numbers
2. Accounts for **every behavior** the ticket describes (not just the most prominent one)
3. Is consistent with the existing analysis (or you've identified where it diverges and why)

If any of these are not true, request more files. **Do NOT advance to Phase 6.**

### Phase 6: Root Cause + Self-Review (Senior Engineer Mode)
After hypothesis solidifies:
- Document exact files, line numbers, code excerpts
- Trace the bug scenario through the code
- **Proactively initiate a senior engineer self-review.** Do not wait for the user to ask. Frame it as: "Let me senior-engineer this and identify edge cases before we finalize."
- See `references/self_review.md` for the checklist

**Exit Gate**: Self-review checklist has been explicitly run (not just "feels solid") AND findings are categorized into must-fix / should-discuss / out-of-scope. If you cannot list at least one finding (even if minor), you probably didn't actually do the review.

### Phase 7: Stakeholder Q&A Anticipation
List likely questions:
- From the client (business impact, data integrity, user experience)
- From technical partners (implementation correctness, side effects)
- Pre-draft answers
- Target 10 Q&A items as a working number

See `references/qa_patterns.md` for common Q&A patterns.

**Exit Gate**: 10 Q&A items drafted with concrete (not hand-wavy) answers. Each answer either gives a specific value/behavior or explicitly states "to be confirmed with [stakeholder]".

### Phase 8: Decision Convergence
- Present alternatives clearly
- Highlight tradeoffs
- Let the user/stakeholders decide
- Lock in the chosen approach

**Exit Gate**: User has explicitly chosen between alternatives (or confirmed there's only one viable approach). Do not start Phase 9 based on your own preference for one option.

### Phase 9: HTML Report Production
Use the template in `assets/report_template.html`. Standard 13-page structure:

1. Cover
2. Executive Summary
3. Bug Overview & Reproduction
4. Impact & Severity
5. Root Cause (file/line references)
6. AsIs Sequence Diagram (inline SVG)
7. ToBe Sequence Diagram (inline SVG)
8. Side Benefits
9. Q&A Table (1/2)
10. Q&A Table (2/2)
11. Impact on Existing Users
12. Long-term Structural Improvement
13. Glossary

If specific stakeholders raise pointed questions after delivery, **append additional pages on-demand** (P.14, P.15...) by duplicating the slide structure. The template includes a comment showing how. Do not pre-populate placeholder pages in the base template.

See `references/template_guide.md` for filling in the template.

**Note on iteration**: After delivery, stakeholders typically come back with follow-up questions or jargon concerns. Treat each round of feedback as triggering a return to the appropriate earlier phase (usually Phase 7 for new questions, Phase 5-6 for new technical findings). Do not treat post-delivery refinement as a separate "phase" — it's a return to the relevant phase with updated input.

**Exit Gate**: HTML report contains content for all 13 standard sections (not just headers), file/line references match what was confirmed in Phase 5, and Q&A items match what was drafted in Phase 7.

## Reference Materials

| File | When to Read |
|---|---|
| `references/phase_details.md` | Need detail on a specific phase's procedure |
| `references/tier_strategy.md` | Classifying files into Tier 1/2/3 |
| `references/self_review.md` | About to do Phase 6 self-review |
| `references/qa_patterns.md` | Drafting Q&A items in Phase 7 |
| `references/template_guide.md` | Filling in the HTML template |
| `assets/report_template.html` | The working HTML template to start from |

## Anti-Patterns (Avoid These)

- ❌ Starting code analysis before confirming the audience and tone
- ❌ Requesting all 15 files at once instead of Tier 1 first
- ❌ Writing the report before root cause is confirmed at code level
- ❌ Skipping self-review because "the analysis seems solid"
- ❌ Listing every possible edge case as "fatal" in self-review
- ❌ Using terms like "race condition", "fire-and-forget" without glossary for non-technical audience
- ❌ Assuming partner/vendor analysis is correct without code-level verification
- ❌ Producing the final HTML without a Q&A section
- ❌ **Advancing silently when user says "just move on"** — name the specific gap, offer to document it, get explicit acknowledgment
- ❌ **Accepting "no more files" without evidence-based callback** — cite specific function calls / imports / types from code already seen that point to missing files
- ❌ Asking generic "他にありますか？" — the answer is always "no"; instead, point at specific symbols whose definitions are missing

## Tone Defaults

- Customer-facing report → です・ます調 (formal)
- Internal team chat → casual
- Technical partner discussion → semi-formal
- Self-review and analysis → harsh but honest

Match the audience. Confirm in Phase 1 if uncertain.
