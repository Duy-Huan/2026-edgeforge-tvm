# Handoff

## Current status (worktree: `outline`, branch: `leafgit/wt/outline`, 2026-12-22)
- `main.pdf`: 8 pages (limit 8; page 8 holds only the last references) after the revision for REVIEW-AGENT-001; no undefined references, no overfull boxes. Nothing committed.
- REVIEW-AGENT-001 C1-C3: text revised, draft response in `rebuttal/review-agent-001-response.md`. Items marked [AUTHOR] there need author data or new experiments. The review matrix in the main checkout was not updated.
- The author will fix `refs.bib` later; do not touch it.
- One LaTeX warning remains: a package requests LaTeX release 2026/06/01 while 2025-11-01 is installed (appeared after adding `siunitx`/`threeparttable`). Output renders correctly.
- All sections rewritten to the LeafGit skills. Floats: Fig. 1 p.2; Tables I, II p.4; Fig. 2 and new Table III (component effects) p.5; Figs. 3, 4 share p.6. Order of the figures is unchanged from the approved layout. LIBERO pooled counts (706 vs. 721 of 800) are read from the bars and match the logged mean deltas.
- Tables I and II follow `ieee-table-architecture`: `siunitx` S columns, `tabular*` at full width, `threeparttable` notes, units and arrows in headers, `\footnotesize`. Values unchanged.

## Open points for the author
1. `refs.bib` was overwritten by a later sync, so the approved fixes are gone: TVM/Ansor/MNN are arXiv again, GR00T authors read "Nvidia Nvidia and :", AWQ has "Yang Shang", titles lack brace protection. Not re-applied.
2. `Liu_2025` is Gensor, not ROLLER. Related Work now names Gensor; ROLLER (Zhu et al., OSDI 22, pp. 233-248) is no longer cited.
3. Fig. 2b shows PyTorch success rates for GR00T N1.6 and pi0 on the laptop GPU, but the text says PyTorch runs out of memory there. Table II's LIBERO mean (-3.5) includes them.
4. Precision of the `torch.compile` runs of GR00T/pi0 on the 8 GB laptop GPU is undocumented.
5. Resolved: size range is 2.0-4.0x over four processors; Table I Size is the laptop CPU build (2.1-4.0x).
6. Reviewer risks: no INT8 baseline, no ablation of the 25 rules or kernels, no latency variance, only 50 LIBERO episodes.

## Next steps
1. Author resolves the open points and checks `main.pdf`.
2. Commit on `leafgit/wt/outline` when approved.
