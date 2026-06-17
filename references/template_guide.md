# Template Guide — Filling in the HTML Report Template

This document explains how to fill in `assets/report_template.html` for a specific bug investigation.

## Template Overview

The template is a self-contained HTML file with 15 pages (slides), each sized 1280x720 (16:9). It uses a clean professional layout with:
- Cover page with branded blue stripe
- Content pages with header (item-id, priority badge, action-title, lead-in), body (two-col / info-table / SVG diagram), and footer
- Inline SVG sequence diagrams for AsIs/ToBe
- Color palette: primary blue `#2563EB`, dark text `#0F172A`, warm grays for backgrounds

The template renders identically in any modern browser (Chrome, Safari, Firefox, Edge).

## Per-Page Filling Instructions

### Page 1 — Cover

Replace:
- `[PROJECT NAME]` (category line) — the project / product name in English, uppercase
- `[TICKET-ID]` (title) — bug ticket identifier (e.g., BUG-1234, JIRA-5678, ISSUE-42)
- Title body — keep "[不具合報告書 / 調査・対応方針報告書]" or adjust
- Subtitle — 1-2 line description of what this report covers
- Date — YYYY.MM.DD format
- `[AUTHOR COMPANY]` — company producing the report

### Page 2 — Executive Summary

Two-column layout. Left = "What is the bug, what causes it, how do we fix it?". Right = "Who is affected, what's the scope, what's the long-term view?".

Each cell should be 2-4 sentences. The takeaway at the bottom is a single-line conclusion.

### Page 3 — Bug Overview & Reproduction

`info-table` format with rows for:
- 発生事象 (Symptom)
- 前提条件 (Prerequisites)
- 発生手順 (Reproduction steps)
- 期待結果 (Expected result)
- 再現確率 (Reproduction frequency, e.g., 0/10)
- 影響度 (Impact rating)
- 不具合ランク (Defect rank)
- 復帰操作 (Recovery procedure)
- 確認バージョン (Affected versions)
- 新規 or 既存 (New or regression)

Use bullet-style content inside cells where needed.

### Page 4 — Impact & Severity

Two-column. Left = conditions (when does this happen / not happen). Right = risk assessment table.

The risk table should include rows for:
- User impact
- Defect rank
- Data corruption risk (typically "なし")
- Payment / transaction risk (typically "なし")
- Effect on sales / inventory (typically "なし")
- User recovery method
- Known incident count

### Page 5 — Root Cause (Code References)

Two-column. Each side covers one code location:
- File path
- Function name
- Line numbers
- Code excerpt in `<div class="code-inline">` (use dark theme with syntax highlighting)
- Problem description

End with a takeaway summarizing the structural root cause.

### Page 6 — AsIs Sequence Diagram

Inline SVG sequence diagram showing the buggy behavior. Use the template SVG as a starting point. Standard structure:
- Actor boxes at top (e.g., App | Server, or App | Timer | API)
- Lifelines as dashed vertical lines
- Events flowing top-to-bottom
- Annotations on the left margin for time markers
- State boxes near lifelines to show server-side state changes
- Color coding: red `#DC2626` for problematic flows, blue `#2563EB` for normal operations

End with a clear "★ 状態乖離発生" (or equivalent) box highlighting the bug's manifestation.

### Page 7 — ToBe Sequence Diagram

Same SVG structure as AsIs, but showing the fixed behavior. Color coding shifts to greens `#059669` for the fix path. End with a "✓ 状態整合" (or equivalent) success box.

If the fix introduces a new actor (queue, mediator, etc.), include it as a third lifeline.

### Page 8 — Side Benefits

Two-column. Left = reliability improvements. Right = maintainability improvements. Each cell describes one benefit in 2-3 sentences.

End with a takeaway noting the broader value of the fix beyond the immediate bug.

### Page 9-10 — Q&A Table

10 Q&A items split into 2 pages (5 each). Use the `info-table` with columns:
- # (Q1, Q2, ...)
- Question (as a stakeholder would phrase it)
- Answer (direct and complete)

See `qa_patterns.md` for question patterns.

### Page 11 — Impact on Existing Users

Single `info-table` covering:
- Data migration requirement (typically "不要")
- Service downtime requirement (typically "不要")
- Backend API changes required
- Impact on currently-affected users
- Recovery procedure for currently-buggy users
- Behavior with old app versions running
- App store review considerations

### Page 12 — Long-term Structural Improvement

Two-column. Left = current structural concerns. Right = proposed long-term improvement.

End with a takeaway clarifying this is a separate, future scope (not the current fix).

### Page 13 — Glossary

Use `info-table` with two columns: term and definition. Include all jargon used in the report. Standard terms to consider:
- Race Condition / レース条件
- Fire-and-Forget / 投げっぱなし通信
- Idempotency / 冪等性
- await
- Action Queue / アクションキュー
- Serialization / 直列化
- Optimistic update / 楽観更新
- Pessimistic update / API応答後更新
- Plus any domain-specific terms

### Adding Stakeholder-Specific Response Pages (On-Demand)

The base template ends at P.13 (Glossary). If a specific stakeholder raises pointed questions after the initial report is delivered, add dedicated pages **as needed** by duplicating the slide structure.

**How to add a new page**:

1. Locate the comment block at the bottom of the template (after the Glossary slide, before `</div></body></html>`):
   ```html
   <!-- ============================================================
        OPTIONAL: ステークホルダー個別回答ページ
        ... usage instructions ...
        ============================================================ -->
   ```

2. **Above** the closing `</div></body></html>`, insert a new slide by copying an existing slide structure (recommend copying Slide 13 / Glossary since it uses `compact-light`).

3. **Modify the new slide**:
   - `item-id`: Change to "NO.XX — [Stakeholder Name] ご指摘事項への回答（1/N）"
   - `priority`: 【 回答 】
   - `action-title`: Summarize the specific issue raised by the stakeholder
   - `lead-in`: One-sentence intro to what this page addresses
   - Body: Use `two-col` layout with sections for the answer
   - `page-footer` page number: P.14 (or whatever the next number is)

4. Use the `compact-light` class on `slide-page` for denser content if needed.

5. For multiple Q&A pages per stakeholder, suffix with (1/2), (2/2), etc.

**Why not pre-populate these in the template**: Empty placeholder pages confuse first-time users and add noise. Add pages only when there's actual stakeholder feedback to address.

## SVG Sequence Diagrams

### Constants

- `viewBox="0 0 1200 470"` for typical sequence diagrams
- Actor boxes: width 160, height 34
- Lifeline positions: actor count determines spacing
- Font: Noto Sans JP, sizes 10 for annotations, 11-12 for events, 14 for actor labels

### Arrow Markers

Always include these in `<defs>`:
```svg
<marker id="ar-dark" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
  <path d="M0,0 L10,5 L0,10 z" fill="#1A2538"/>
</marker>
<marker id="ar-blue" ... fill="#2563EB"/>
<marker id="ar-red" ... fill="#DC2626"/>
<marker id="ar-green" ... fill="#059669"/>
<marker id="ar-back" viewBox="..." refX="1" ...>  <!-- For response arrows -->
```

### Color Conventions

- Blue `#2563EB`: normal operation, request lines
- Red `#DC2626`: problematic operations (bugs), warning callouts
- Green `#059669`: fixed/correct operations, success callouts
- Orange `#D97706`: warning / time-passage annotations
- Dark `#1A2538`: dashed return arrows

### Layout Tips

- Time markers (e.g., "[t=0]", "10分以上経過") on left margin around x=30
- Annotation text above arrows
- State boxes adjacent to lifelines (slight offset)
- Final outcome box spanning the full width at the bottom

## Validation Before Sharing

Before sending the report:

1. **Open in a browser** — does it render correctly?
2. **Page count** — does it match what you expect (typically 13-15)?
3. **Search for placeholders** — `[XXX]`, `TODO`, `要修正` should not appear
4. **Tag balance** — run a quick `grep -c "<div"` vs `grep -c "</div>"` to check
5. **All references filled in** — file paths, line numbers, ticket IDs match the actual code
6. **Audience tone consistent** — formal throughout if formal report
7. **Glossary covers all jargon used in body**

## File Naming Convention

Suggested format: `[TICKET-ID]_investigation_report.html`

Examples:
- `BUG-1234_investigation_report.html`
- `JIRA-5678_investigation_report.html`
- `ISSUE-42_investigation_report.html`
