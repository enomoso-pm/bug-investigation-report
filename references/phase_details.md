# Phase Details — Bug Investigation & Report Workflow

This document expands each of the 9 phases with concrete procedures, example dialogues, decision criteria, and the **exit gate** that must be cleared before advancing to the next phase.

---

## Phase 1: Context Confirmation

**Goal**: Establish enough context that all subsequent analysis is aimed at the right audience with the right tone.

**Mandatory questions**:
1. Who is the final report for? Pick one or multiple:
   - Client (the customer / paying party)
   - Technical partner (vendor / outsourced engineering team)
   - Internal team
2. What tone? (formal / semi-formal / casual)
3. Who are the named stakeholders? (PM, engineers, decision-makers)
4. What existing analysis exists? (ticket text, PPT, sequence diagrams, meeting minutes)
5. What has already been agreed between parties?

**Example dialogue**:
> User: "There's a bug we need to investigate."
>
> Skill: "Before I dive in, can you share:
> 1. Who is the final report for? (client / vendor / internal)
> 2. Preferred tone? (formal / casual)
> 3. Who are the stakeholders involved?
> 4. Any existing analysis I should be aware of?"

**Do not proceed to Phase 2 until these are answered.**

---

## Phase 2: Fact Confirmation

**Goal**: Verify the bug ticket details and capture them in a structured form.

**Required fields**:
- Bug ID (e.g., TICKET-XXX)
- Reporter and date
- Reproduction steps
- Prerequisites (state, user actions)
- Actual result vs expected result
- Reproduction frequency (X/Y attempts)
- Affected versions / platforms
- Severity / impact rating / defect rank
- Recovery procedure
- New defect or regression of existing?

**Common gaps**:
- Reproduction frequency missing → ask
- Affected versions unclear → ask
- Recovery procedure not stated → ask

**Output**: A structured summary that becomes the basis for slide 3 of the final report (Bug Overview & Reproduction).

---

## Phase 3: Existing Analysis Review

**Goal**: Understand what the vendor or partner team has already concluded, and identify gaps.

**Procedure**:
1. Read all existing analysis (PPT, written hypothesis, sequence diagrams)
2. Validate the logic of each claim
3. Mark items that need code-level verification
4. Note any claims that seem unsupported or contradictory

**Output**:
- A list of confirmed hypothesis points
- A list of unconfirmed claims requiring code verification
- A list of any concerns with the existing analysis

**Caution**: Do not assume partner/vendor analysis is correct. The most common mistake is taking their root cause at face value and missing a more fundamental issue underneath.

---

## Phase 4: File List & Tier Classification

**Goal**: Identify which files in the codebase are likely relevant, without requesting too many at once.

**Procedure**:
1. Ask the user for the codebase file list (output of `ls -R`, `find`, or similar)
2. Use grep/structural analysis to identify candidate files
3. Classify into Tiers (see `tier_strategy.md`)
4. Present the Tier 1 list and explicitly request those files

**Example output**:
> "Based on the bug description, I've identified these candidates:
>
> Tier 1 (must read):
> - `path/to/core_logic.ext`
> - `path/to/state_management.ext`
> - ...
>
> Tier 2 (likely needed): ...
>
> Could you share the Tier 1 files first?"

**Critical**: Do not request all tiers at once. Request Tier 1, analyze, then proceed.

---

## Phase 5: Iterative File Investigation

**Goal**: Trace the bug through the actual code to pinpoint the root cause (specific file + line numbers).

**Procedure**:
1. Read each requested file with a senior engineer mindset
2. Document key observations per file
3. Identify what's missing — request additional files or specific functions
4. Continue until a coherent end-to-end trace of the bug exists

**Output for each iteration**:
- Confirmed facts about the code
- Open questions
- Next files needed

**Stopping criterion**: You can write a complete sentence describing the bug's cause that references specific file paths and line numbers, and that explanation accounts for all observed behaviors in the ticket.

**Anti-patterns**:
- Requesting "everything related" instead of working in tiers
- Skimming files without noting line numbers
- Forming conclusions before seeing key files

---

## Phase 6: Root Cause Confirmation + Senior Engineer Self-Review

**Goal**: Lock in the root cause AND honestly evaluate the proposed fix.

**Procedure**:

1. Write the root cause statement with file + line references
2. Trace the bug scenario step-by-step through the code
3. **Proactively initiate self-review**. Do not wait. Say:
   > "Let me senior-engineer this proposal and look for edge cases before we move on."

4. Run through the self-review checklist (see `self_review.md`)
5. Surface real defects honestly
6. Distinguish real defects from acceptable design tradeoffs

**Output**:
- Confirmed root cause
- Proposed fix with known limitations
- List of edge cases (categorized as: must-fix / acceptable / out-of-scope)

**Caution**: Avoid perfection mode. If you find yourself listing every theoretical concern as "fatal", step back. Most concerns are manageable design tradeoffs.

---

## Phase 7: Stakeholder Q&A Anticipation

**Goal**: Pre-draft answers to questions stakeholders are likely to ask, so the final report addresses them proactively.

**Target**: 10 Q&A items, sorted by importance.

**Question categories**:
- Business impact (data integrity, user safety, revenue)
- Operational (deployment risk, rollback, monitoring)
- Technical correctness (does the fix actually fix it?)
- Edge cases (what about scenario X?)
- Side effects (will this break anything else?)
- Long-term (technical debt, architectural concerns)

See `qa_patterns.md` for ready-to-adapt patterns.

**Output**: 10 Q&A items in a structured table.

---

## Phase 8: Decision Convergence

**Goal**: Pick the approach to take to the report, based on stakeholder discussion.

**Procedure**:
1. Present alternatives clearly (if multiple exist)
2. Show tradeoffs in a comparison table
3. Let the user / stakeholders decide
4. Capture the rationale for the chosen approach

**Output**: A documented decision with reasoning. This becomes the centerpiece of the ToBe section.

---

## Phase 9: HTML Report Production

**Goal**: Produce a customer-ready HTML report.

**Procedure**:
1. Copy `assets/report_template.html` to a working location
2. Fill in placeholders section by section
3. Replace generic SVG sequence diagrams with bug-specific ones
4. Verify all stakeholders, products, and identifiers are filled in correctly
5. Validate (page count, anchor links, etc.)

See `template_guide.md` for placeholder-by-placeholder instructions.

**Standard structure** (adjust based on need):
| Page | Section |
|---|---|
| 1 | Cover |
| 2 | Executive Summary |
| 3 | Bug Overview & Reproduction |
| 4 | Impact & Severity |
| 5 | Root Cause (file/line refs) |
| 6 | AsIs Sequence Diagram |
| 7 | ToBe Sequence Diagram |
| 8 | Side Benefits |
| 9-10 | Q&A Table |
| 11 | Impact on Existing Users |
| 12 | Long-term Structural Improvement |
| 13 | Glossary |

If specific stakeholders raise additional pointed questions after delivery, add P.14, P.15... on-demand by duplicating the slide structure. See `template_guide.md`.

---

## Iteration After Phase 9 (Not a Separate Phase)

After the report is delivered, stakeholders typically come back with:
- Jargon they didn't understand → return to relevant slides and apply plain-language replacements
- Additional questions → return to **Phase 7** to draft new Q&A items
- New technical findings or pushback on the proposed approach → return to **Phase 5-6** for re-analysis
- Tone or formatting concerns → adjust in-place

**Important**: Do not treat post-delivery refinement as a separate phase. Instead, identify which earlier phase the new input affects, and re-enter that phase with the new information. This keeps the workflow disciplined — the exit gates of each phase still apply when you re-enter.

**Plain-language replacements** (common examples for the final pass):
| Jargon | Plain |
|---|---|
| Optimistic update | API送信時に状態を先行更新する方式 |
| Pessimistic update | APIの応答を受け取ってから状態を更新する方式 |
| Race condition | 並列処理の到達順による結果のばらつき |
| Fire-and-forget | 投げっぱなし通信 |
| Idempotency | 何度実行しても同じ結果になる性質 |

When in doubt, add to glossary instead of replacing inline. Both is safest.
