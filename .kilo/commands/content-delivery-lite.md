---
description: L1 knowledge delivery — books, long docs, reports via CONTENT.md state machine (not code implement).
agent: docs-specialist
replay: safe
---

# Content Delivery Lite（知識成果物・長文）

**Goal**: **コード以外**の成果物（調査報告、事業書、書籍の章）を `docs/plans/CONTENT.md` で管理する。`/delivery-lite` の知識版。

> **文案の並行走り**: 小説・エッセイ・台本は `/writing`（探索→構成→清書）と併用可。`CONTENT.md` は**進捗表**、`/writing` は**文章の作り方**。

## Applicability

- **L1 (default)**: this workflow + `CONTENT.md`
- **L0**: single section or memo → SSOT update may be skipped (user says "L0")
- **Strategy / market**: for larger work, enter via `/market-plan` or `/research` and link results with `plan-md` + a CONTENT row
- **L2/L3**: `/sprint-plan`, `/self-improve` (process only)

## Steps

1. Read `AGENTS.md` §3 and `docs/plans/CONTENT.md` (if absent, copy `CONTENT.example.md`).
2. **Memory (entry)**: 制約・文体ルールに触れるとき `memory_recall`（`memory_save` 不可なら `docs/USAGE.ja.md` §5.1 で設定確認）。
3. **Outline**: add chapters/sections to the CONTENT table as `todo`. Structure can also live in `docs/plans/<id>-outline.md` via `plan-md`.
4. **Write**: keep exactly one `doing`; use `writing-for-agents` / `documentation-localization` as needed.
5. **Verify**: `python3 scripts/plan_content.py docs/plans/CONTENT.md`.
6. **Complete**: `done` + evidence (draft path, word count, review date). Memory holds **decisions and style rules** only.
7. **Commit + push**: chapter done and verified → **`/commit-audit`** → **commit + `git push`** (see AGENTS §3; not `main`).

## Output

- Updated `CONTENT.md` and draft files
- Chat carries the summary only

## Gates

- **Gₐ**: get approval for publishing, contracts, or third-party asset rights.
- **Gₑ**: no `done` without evidence (`plan_content.py`).
- **Gₒ**: separate fact from inference (same as `/research` for research work).
