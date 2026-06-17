# Q&A Patterns — Anticipating Stakeholder Questions

This document provides common Q&A patterns that recur in bug investigation reports. Use it to draft 10 Q&A items quickly in Phase 7.

## General Approach

For each Q&A item:
1. State the question as the stakeholder would phrase it
2. Provide a direct, honest answer
3. If the answer is "yes, this could happen" — explain the mitigation
4. If the answer is "no" — explain why structurally

## Pattern Library

### Category A: Functional Correctness

#### A1. Does the fix completely solve the reported bug?
**Template answer**: 
> Yes / Partially. The fix addresses [root cause] by [mechanism]. The reported scenario [reproduction steps] no longer occurs because [reasoning].

#### A2. Are there any scenarios where the bug could still occur?
**Template answer**:
> [Honest assessment]. The fix covers [scenarios X, Y, Z]. The remaining risk is [scenario W], which is [low/medium/high] likelihood because [reasoning].

#### A3. Could the fix accidentally lock users out of [some functionality]?
**Template answer**:
> No. The fix changes [specific behavior] but does not affect [adjacent functionality]. [Adjacent functionality] continues to operate as before.

### Category B: Data Integrity & Business Impact

#### B1. Is there any risk of data corruption or loss?
**Template answer**:
> No. The fix is limited to [specific layer] and does not affect [data storage / transaction / database].

#### B2. Could the fix affect billing, sales, or business metrics?
**Template answer**:
> [Honest assessment]. The fix affects [behavior X] which [does / does not] flow into business metrics. If concerned, [analytics layer] should be reviewed.

#### B3. Is there a risk that users could perform [restricted action] when they shouldn't?
**Template answer**:
> No. The restriction on [action] is enforced at [server / authorization layer], which is not modified by this fix.

### Category C: User Experience

#### C1. Will users experience any new delays or sluggishness?
**Template answer**:
> [Honest assessment]. Normal cases: ~[X seconds] additional latency. Degraded network: up to [Y seconds]. We recommend on-device verification to confirm acceptability.

#### C2. Will users see any confusing intermediate states (e.g., flickering UI)?
**Template answer**:
> [Honest assessment]. During [specific operation], users may briefly see [intermediate state] for [duration]. This is acceptable / requires UI mitigation [decision pending].

#### C3. Will users need to update the app / re-login / re-configure anything?
**Template answer**:
> App update is required to receive the fix. No re-login or re-configuration needed. Existing app state is preserved across the update.

### Category D: Operational

#### D1. Does this require server-side / backend changes?
**Template answer**:
> No, the fix is contained to the [client / app] layer. Backend APIs remain unchanged.

#### D2. Does this require service downtime or maintenance windows?
**Template answer**:
> No. Standard app update rollout. No service interruption.

#### D3. Does this require any data migration?
**Template answer**:
> No. The fix changes logic only, not data structures or storage.

### Category E: Edge Cases

#### E1. What happens if [edge condition X]?
**Template answer**:
> [Specific behavior with reasoning]. This is [acceptable / handled / out-of-scope].

#### E2. What happens with multiple devices / multiple sessions?
**Template answer**:
> [Specific behavior]. The fix operates per-device, so multi-device behavior is [unchanged / improved / unaffected].

#### E3. What happens during poor network conditions?
**Template answer**:
> [Specific behavior]. The fix includes [timeout / retry / fallback] which handles network instability by [mechanism].

### Category F: Existing Users

#### F1. Are users currently in a buggy state automatically recovered?
**Template answer**:
> Yes / No. [If yes]: Recovery happens [automatically / on next action / on app restart]. [If no]: A manual recovery procedure is [described / not needed].

#### F2. Does the fix change behavior for users who aren't affected by the bug?
**Template answer**:
> No / Minimal. Users not in the bug's trigger conditions experience [no change / minor change]. Risk to unaffected users is low.

### Category G: Long-term

#### G1. Is this a workaround or a proper fix?
**Template answer**:
> [Honest assessment]. The fix is [a proper fix / a targeted mitigation]. A deeper architectural improvement is [proposed separately / not needed / out-of-scope].

#### G2. Does this fix prevent similar bugs in the future?
**Template answer**:
> [For this specific case / by extending the pattern]. To prevent the entire class of issues, [longer-term architectural change] would be needed.

### Category H: Verification

#### H1. How will we verify the fix actually works?
**Template answer**:
> Verification requires [code review / unit test / integration test / on-site testing]. The bug's low reproduction rate means [verification strategy].

#### H2. If a similar bug reappears, how can we detect it quickly?
**Template answer**:
> Logs / monitoring hooks [are / will be] added at [specific points]. Future incidents can be diagnosed by [procedure].

## Selecting 10 Q&A Items

Aim for coverage across categories. Suggested mix:
- 2-3 functional correctness items
- 1-2 data integrity items
- 1-2 user experience items
- 1 operational item
- 1-2 edge case items
- 1 existing user item
- 1 verification item

Adjust based on what the specific bug and stakeholders care about most.

## Anti-Patterns

- ❌ Q&A items that are obviously yes/no without explanation
- ❌ Q&A items the user didn't actually ask and would never ask
- ❌ Q&A items that hide real concerns behind confident "no"
- ❌ Q&A items that are duplicates of each other phrased slightly differently
- ❌ Listing 20+ Q&A items (dilutes attention; pick the 10 most likely)
