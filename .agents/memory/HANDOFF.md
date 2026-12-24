# Handoff

## Current status (worktree: `outline`, branch: `leafgit/wt/outline`, 2026-12-24)
- `main.pdf`: 8 pages: exactly 7 of content (page 7 is full, so any added line moves text to page 8 and references to page 9), references alone on page 8 (`\clearpage` and `\balance` in `main.tex`; `flushend` removed). `IEEEcontrol.bib` applies the IEEE rule "more than six authors: first author et al." and must stay in `\bibliography{IEEEcontrol,refs}`. No undefined references, no overfull boxes. The changes of 2026-12-24 are not committed.
- Self-review with the 06 skills: `.paper_materials/reviews/self-review-20261224.md`. Round 1: 63; round 2: 72 (Accept with Revisions). The rest needs experiments. The report was not ingested, because LeafGit tools write to the protected main checkout.
- REVIEW-AGENT-001 C1-C3: `rebuttal/review-agent-001-response.md`, rewritten to the 09 skills, with the questions for the author at its end. The review matrix in the main checkout was not updated.
- Headline means exclude SmolVLA (gate failure): 2.61/1.20/2.73/2.34x latency, computed from the rounded cells of Table I. Table II still includes SmolVLA because per-framework values are not in the repo.
- Experiments still to run: `rebuttal/experiment-protocol.md`.
- The author block in `main.tex` shows real names; restore the anonymous block for a double-blind venue.

## Changes of 2026-12-24
- Section IV: new closing subsection IV-G Limitations (moved out of IV-D); four cells of at most 1.04x called parity; energy not compared across machines; Section IV-F shortened to stay within 8 pages.
- Section II: added QuaRot, tritonBLAS, QuantVLA, FoldQuantVLA (closest work on policies), VLAQuantBench. Metadata taken from arXiv or the NeurIPS proceedings.
- Hidet metadata confirmed. Transfer-tuning: authors, venue, and page count confirmed, page range 28-39 not.
- Citation sentences flagged by `ref_check` (search hours, VNNI/sdot, ROLLER, AutoTVM time) corrected; they now pass. New sentences on papers outside NotebookLM were compared with web pages only.

## Open points for the author
1. `refs.bib` display defects: literal braces in the TVM and Ansor titles, "Gpt3. int8 ()" for LLM.int8(), "2024" and a broken URL in SpinQuant, lower-cased acronyms.
2. Fig. 2b shows PyTorch success rates for GR00T N1.6 and pi0 on the laptop GPU, but the text says PyTorch runs out of memory there. Table II's LIBERO mean (-3.5) includes them.
3. Precision of the `torch.compile` runs of GR00T/pi0 on the laptop GPU is undocumented.
4. TODO comments in `sections/methodology.tex` and `sections/experiments.tex`: rule derivation set, sdot signedness, Hadamard block remainder, gate/evaluation overlap, data that selected the FP32 exceptions.
5. Author decision (2026-12-22): report only numbers with known measurement conditions. Removed: RoIAlign/resize/SiLU timings (processor unknown), GR00T action error (undefined), 73% of peak VNNI throughput (method unknown), and Table III. See "Not recorded" in `.paper_materials/02_experimental_log.md`. Measured unfavorable results and limitations stay in the paper.
6. `others/raw_outputs/draft_from_claude.tex` was deleted in commit 62c52a6; recover it with `git show 957d48f:others/raw_outputs/draft_from_claude.tex`.

## Pitfall
- A `% TODO` comment inserted in the middle of a paragraph line comments out the rest of the line. Always end the comment with a line break.
- On 2026-12-24 `refs.bib` was reset twice to the committed version while it was locked, which dropped five new entries and produced `[?]`. The author unlocked it, and the entries were added again in the BibTeX style of Google Scholar (Scholar itself blocks automated access; metadata from arXiv and NeurIPS). Page range 28-39 of Transfer-tuning is now confirmed through Crossref. If `[?]` returns, compare `refs.bib` with the `\cite` keys first.

## Next steps
1. Author answers the questions in the response file and checks `main.pdf`.
2. Run E1 (rules) and E2 (quantized baselines); they decide the next review.
3. Commit on `leafgit/wt/outline` when approved.
