# Skill Proposals

## 2026-12-21 — Add NotebookLM CLI protocol to `proj-domain` / research workflow
- **Target**: `.agents/skills/proj-domain/SKILL.md` (and already added to `skills/notebooklm_research.md`).
- **Reason**: Reading raw reference PDFs consumes excessive context tokens. This project is bound and locked to NotebookLM (`77934dd5-1b2b-4974-9a4a-6a7daeea701c`, 33 sources), and LeafGit provides `/usr/lib/leafgit/bin/notebooklm` CLI as well as `notebooklm_query` MCP.
- **Proposed addition**: Always query NotebookLM (via `notebooklm_query` MCP or `/usr/lib/leafgit/bin/notebooklm ask -n 77934dd5-1b2b-4974-9a4a-6a7daeea701c "<question>"`) for literature facts, baseline numbers, and related-work claims instead of reading raw PDFs.

## 2026-12-21 — Typeset inline numbers in math mode (`$...$`)
- **Target**: `.agents/skills/proj-domain/SKILL.md` (already added to `skills/ieee_conference.md`).
- **Reason**: Author style rule for consistent IEEE typography.
- **Proposed addition**: Wrap all numeric quantities, measurements, percentages, speedups, and ranges in prose inside `$...$` (excluding proper nouns/model/hardware identifiers such as `INT8`, `FP32`, `ResNet-50`, `RTX 5070`).

## 2026-12-21 — TikZ & IEEE Figure Aesthetics Rules
- **Target**: `.agents/skills/proj-domain/SKILL.md` (already added to `skills/tikz_diagram.md` and `skills/ieee_conference.md`).
- **Reason**: Author visual review identified text/line overlaps and oversized multi-panel floats spilling into References.
- **Proposed addition**: Never draw lines/strikethroughs across text; omit `[Ours]` tags in favor of color-coded legends; bound tall multi-panel figures with `height<=0.45\textheight, keepaspectratio` and use `\FloatBarrier` before References so no figure floats into the bibliography.
