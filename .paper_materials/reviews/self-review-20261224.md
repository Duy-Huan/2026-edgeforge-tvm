# Self-review (2026-12-24)

## Round 2, after the revision

| Dimension | Weight | Round 1 | Round 2 |
|---|---|---|---|
| Novelty and prior-art positioning | 25% | 60 | 72 |
| Methodology and experimental soundness | 35% | 55 | 58 |
| Claims support and evidence alignment | 20% | 68 | 86 |
| Writing clarity and community value | 20% | 78 | 84 |
| **Overall** | | **63** | **72 (Accept with Revisions)** |

The scores are the judgement of the agent that also revised the paper, so they are not independent.

- Closed: Major 1, 2, 5, 6, 7, 8; Minor 1-7.
- Open, needs experiments: Major 3 (quantized and half-precision baselines) and Major 4 (rules against stock TVM and MetaSchedule, held-out models, ablation). The text states both limits, but soundness cannot rise without the runs, and the total stays below the accept-ready threshold of 85.
- Open, needs the author: Minor 8, and the TODO comments in the .tex files.
- Not checked by `ref_check`, because the papers are not in NotebookLM: the sentences on LLM.int8(), AWQ, Hidet, Transfer-tuning, the review cited for VLA policies, QuaRot, tritonBLAS, FoldQuantVLA, VLAQuantBench, and QuantVLA. The last five and Transfer-tuning were compared with their arXiv or proceedings pages.

# Round 1 (state of commit ad70534)

## Summary and score

EdgeForge-TVM combines static INT8 convolutions, rotated per-row dynamic INT8 matrix products, hand-written kernels, graph rewrites, and 25 schedule rules in one TVM Relax compiler. It is evaluated on 13 models and four processors against unquantized baselines. The breadth and the open reporting of unfavorable results are strengths. The scheduling claim has no ablation, no baseline is quantized, and the closest work on quantized VLA execution is not cited.

| Dimension | Weight | Score |
|---|---|---|
| Novelty and prior-art positioning | 25% | 60 |
| Methodology and experimental soundness | 35% | 55 |
| Claims support and evidence alignment | 20% | 68 |
| Writing clarity and community value | 20% | 78 |
| **Overall** | | **63 (Revise and Resubmit)** |

Verdicts: novelty 3/5 (applied combination); claims support Neutral; experimental soundness Neutral; question importance Positive; writing clarity Positive; community value Neutral (no artifact statement).

## Strengths

- Four processors, 13 models, and latency, energy, memory, size, benchmark accuracy, and closed-loop success for the same builds.
- The gate failure of SmolVLA, the loss of pi0, and the 1.01x cell are reported.

## Major Comments

1. [CITE_GROUNDING] Target Span: sections/related.tex:L13-L18. FoldQuantVLA (arXiv:2609.24433) already combines block Hadamard transforms (size 64), dynamic per-token quantization, and native integer kernels for GR00T and pi0.5 on Jetson AGX Orin, against BF16 TensorRT. VLAQuantBench (arXiv:2609.25376) and QuantVLA (arXiv:2602.20309) are missing too. Required Fix: cite them and state the remaining difference (CPU targets, CNN and language models, no calibration for matrix products, compiler integration).
2. [CITE_GROUNDING] Target Span: sections/related.tex:L4-L5. The rotation and per-token scheme is that of QuaRot, which is not cited; tritonBLAS (arXiv:2512.04226) selects kernels analytically without tuning. Required Fix: cite both and position the rules against them.
3. [NEEDS_EXP] Target Span: sections/experiments.tex, label sec:accuracy. No quantized or half-precision baseline (ORT INT8, TensorRT FP16/BF16/INT8), so the gain of the compiler is not separated from the gain of INT8. Required Fix: experiment E2 of rebuttal/experiment-protocol.md.
4. [NEEDS_EXP] Target Span: sections/methodology.tex:L30. The 25 rules are a headline contribution without comparison with stock TVM or MetaSchedule, without held-out models, and without a stack ablation. Required Fix: experiments E1 and E3.
5. [TEXT_REWRITE] Target Span: sections/experiments.tex:L14-L18. Four latency cells lie between 1.01x and 1.04x, and no run-to-run variation is given, yet the text claims the lowest latency everywhere. Required Fix: call these cells parity; E-runs with at least five launches would settle them.
6. [TEXT_REWRITE] Target Span: sections/experiments.tex:L20. Joules per pi0 chunk are compared between the laptop (CPU package plus GPU board) and the Orin (whole module), which are different system boundaries. Required Fix: state that absolute values do not compare across machines.
7. [TEXT_REWRITE] Target Span: sections/introduction.tex:L4, sections/abstract.tex:L2. "Bound by weight traffic rather than by arithmetic throughput" is stated for all edge networks and never measured. Required Fix: claim only what follows from batch size one.
8. [TEXT_REWRITE] Target Span: sections/conclusion.tex:L4. "Every build outperformed" ignores the parity cells, the failed gate, and the metric. "Missing integer kernels" is unsupported. Required Fix: name latency, accepted builds, and parity.

## Minor Comments

1. [CITE_GROUNDING] Target Span: sections/introduction.tex:L6. Hours of tuning and dependence on shapes are attributed to four papers; only Ansor states "several hours". Required Fix: attribute separately.
2. [CITE_GROUNDING] Target Span: sections/introduction.tex:L4. The cited paper covers VNNI and Turing GPUs, not Arm sdot. Required Fix: narrow the citation.
3. [CITE_GROUNDING] Target Span: sections/related.tex:L5. ROLLER also measures its top candidates on the device; "10.9 h" should be shown as derived from 39,250 s. Required Fix: correct both.
4. [TEXT_REWRITE] Target Span: sections/methodology.tex:L30. The text does not say that the rules come from CNN schedules, so the CNN results may be in-sample. Required Fix: say so.
5. [VISUAL_FIX] Target Span: tab:gains. The laptop-GPU cells of GR00T N1.6 and pi0 rest on one baseline, but the table does not say so. Required Fix: table note.
6. [TEXT_REWRITE] Target Span: sections/experiments.tex, label sec:accuracy. Limitations stand in the middle of the results and are repeated in the next subsection. Required Fix: one closing subsection.
7. [TEXT_REWRITE] Target Span: sections/methodology.tex:L32. Thread pinning is known (one thread per performance core) but not reported. Required Fix: add it.
8. [NEEDS_EXP] Target Span: sections/methodology.tex:L7-L20. Operand signedness for Arm sdot, dimensions not divisible by the Hadamard block, and the SmolLM2 sequence length are not documented. Required Fix: author input.
