# Handoff

## Current status (worktree: `outline`, branch: `leafgit/wt/outline`, 2026-12-22)
- `main.pdf`: 8 pages (limit 8; page 8 holds only the last references) after the revision for REVIEW-AGENT-001; no undefined references, no overfull boxes. Nothing committed.
- REVIEW-AGENT-001 C1-C3: text revised, draft response in `rebuttal/review-agent-001-response.md`. Items marked [AUTHOR] there need author data or new experiments. The review matrix in the main checkout was not updated.
- Headline means exclude SmolVLA (gate failure): 2.61/1.20/2.73/2.34x latency, computed from the rounded cells of Table I. Table II still includes SmolVLA because per-framework values are not in the repo.
- `refs.bib` was re-synced by the author with new keys. Added: `black2025pi0` and `chen2018learning` (the sync had mapped pi0 to a survey and AutoTVM to a quantization white paper), `zhu2022roller` (checked against the PDF), `ding2023hidet` and `gibson2022transfer` (from model memory; the author must verify them). Existing entries untouched.
- Experiments still to run: `rebuttal/experiment-protocol.md`.
- The author block in `main.tex` now shows real names; restore the anonymous block for a double-blind venue.
- One LaTeX warning remains: a package requests LaTeX release 2026/06/01 while 2025-11-01 is installed (appeared after adding `siunitx`/`threeparttable`). Output renders correctly.
- All sections rewritten to the LeafGit skills. Floats: Fig. 1 p.2; Table I p.4; Fig. 2 and Table II p.5; Figs. 3, 4 share p.6. Order of the figures is unchanged from the approved layout. LIBERO pooled counts (518 vs. 529 of 600, without SmolVLA) are read from the bars and match the logged mean deltas.
- Tables I and II follow `ieee-table-architecture`: `siunitx` S columns, `tabular*` at full width, `threeparttable` notes, units and arrows in headers, `\footnotesize`. Values unchanged.

## Open points for the author
1. `refs.bib` display defects left for the author: literal braces in the TVM and Ansor titles, "Gpt3. int8 ()" for LLM.int8(), "2024" and a broken URL in SpinQuant, lower-cased acronyms.
2. Not cited for lack of a verified source: tritonBLAS, DeepliteRT, TorchAO, ActQuant, MixQuant, FoldQuantVLA.
3. Fig. 2b shows PyTorch success rates for GR00T N1.6 and pi0 on the laptop GPU, but the text says PyTorch runs out of memory there. Table II's LIBERO mean (-3.5) includes them.
4. Precision of the `torch.compile` runs of GR00T/pi0 on the 8 GB laptop GPU is undocumented.
5. Resolved: size range is 2.0-4.0x over four processors; Table I Size is the laptop CPU build (2.1-4.0x).
6. Reviewer risks: no INT8 baseline, no ablation of the 25 rules or kernels, no latency variance, only 50 LIBERO episodes.
7. Author decision (2026-12-22): report only numbers with known measurement conditions. Removed from the paper: RoIAlign/resize/SiLU timings (processor unknown), GR00T action error (undefined), 73% of peak VNNI throughput (method unknown), and with them Table III. They can return once the blanks under "Not recorded" in `.paper_materials/02_experimental_log.md` are filled. Measured unfavorable results and limitations stay in the paper.
8. `others/raw_outputs/draft_from_claude.tex` was deleted in commit 62c52a6; recover it with `git show 957d48f:others/raw_outputs/draft_from_claude.tex`.

## Latest changes
- Table III removed; Section IV-E now reports only the SmolLM2 rotation and TopFormer FP32-layer effects in prose. Section IV-F rewritten, with GPU-build and Orin-rollout evidence from `qualitative_gpu` and `policies_orin`; the log has a new supplement read from the images.

## Next steps
1. Author resolves the open points and checks `main.pdf`.
2. Commit on `leafgit/wt/outline` when approved.
