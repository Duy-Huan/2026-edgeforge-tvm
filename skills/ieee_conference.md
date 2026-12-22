# IEEE Conference / Journal Writing Skill

## Mandatory Rules
- Use `IEEEtran` two-column format (`\documentclass[conference]{IEEEtran}`).
- Keep Abstract under 200 words, self-contained with quantitative highlights.
- Every figure MUST be standalone TikZ in `images/<name>.tex`, compiled to `images/<name>.pdf`, and included via `\includegraphics[width=\columnwidth]{images/<name>.pdf}`.
- Verify every `\cite{...}` via `verify_citations()` and `read_cited_paper()`.
- Typeset all numeric quantities, counts, percentages, ratios, and ranges in prose inside inline math mode `$...$` (e.g., `$4\times$`, `$13$ models`, `$87.3\%$`, `$2.1$--$4.0\times$`, `$6$\,MB`). Keep proper nouns, model names, hardware identifiers, and data-type tokens in text mode (e.g., `INT8`, `FP32`, `PyTorch~2`, `ResNet-50`, `SmolLM2`, `RTX 5070`).
- **Figure & Float Aesthetics:** Force floats to top (`[!t]`), keep figures/tables within column or text margins with zero overflow (`keepaspectratio` with bounded `width` and `height` for tall multi-panel images), ensure 100% legibility at A4 scale, avoid redundant figures/tables, and visually inspect every rendered page of `main.pdf`.
