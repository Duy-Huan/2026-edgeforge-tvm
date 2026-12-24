# Response to REVIEW-AGENT-001 (draft)

Status: C1 partly answered, C2 answered by a narrower claim only, C3 mostly answered. The questions for the author at the end must be settled before this is sent.

## REVIEW-AGENT-001-C1: laptop-GPU baselines, OOM, matched precision

> Which exact engine and precision produced each laptop-GPU latency ratio and LIBERO reference for GR00T N1.6 and π₀, and how were OOMs handled in each aggregate? How do the main results change against matched ORT QDQ and optimized TensorRT FP16/BF16 baselines?

`torch.compile` alone produced both ratios (1.49× for GR00T N1.6, 1.78× for π₀), because ONNX Runtime and PyTorch ran out of memory in FP32 on the 8 GB laptop GPU. An OOM is never counted as a win: the ONNX Runtime and PyTorch aggregates in Table II leave out both models. Without them the laptop-GPU mean falls from 1.20× to 1.12×, and the paper reports both values. The note of Table I now names the single baseline. `torch.compile` used about 6–7 GB of GPU memory, less than the FP32 weights, so it did not hold the full FP32 model on the device; we cannot state its exact precision. The PyTorch success rates in Fig. 2b serve as accuracy references only.

We did not run ORT INT8 or TensorRT baselines, so we cannot say how the results change against them. Section IV-G opens with this limit: the gains combine INT8 with the compiler. You were also right about the small margins. Four cells between 1.01× and 1.04× are now called parity, since we report no run-to-run variation.

Changed: Sections IV-A, IV-B, IV-G; note of Table I; conclusion.

## REVIEW-AGENT-001-C2: derivation and generalization of the 25 rules

> Which models and targets were used to derive the 25 rules, and on genuinely held-out workloads how do their compilation time and same-precision latency compare with stock TVM and MetaSchedule? Which gains remain when the graph rewrites and runtime are held fixed?

The rules were distilled from MetaSchedule-tuned CNN schedules, whose tuning took 11–19 h per CNN; the Orin CPU needed additional Arm rules. We have neither a held-out test nor a comparison with stock TVM or MetaSchedule at equal precision, and we did not separate the rules from the graph rewrites and the runtime. We therefore narrowed the claim. The paper now says that the rules suffice for the 13 evaluated models, not that they match tuned schedules or generalize. Section II says the same where it compares the rules with ROLLER, tritonBLAS, and Transfer-tuning.

Changed: Sections II, III-D, IV-G; conclusion.

## REVIEW-AGENT-001-C3: status of the accuracy gate

> Is the 0.99 cosine gate a hard acceptance criterion, and which reported builds failed it or required FP32 exceptions? Were the gate inputs and exception-selection data disjoint from the final evaluation, and what do the paired rollout outcomes show about how often a passing build still loses task success?

Yes, a build that fails the gate is not accepted. SmolVLA fails it on both machines (0.989 and 0.986). It is now reported as a diagnostic build and excluded from every mean in Table I. Two models needed FP32 exceptions: TopFormer (first six convolutions) and π₀ (five input and output projections).

A passing build can still lose success. Six of the eight GR00T N1.6 and π₀ builds trail the best floating-point baseline, by 2–10 points:

| Policy (INT8 vs. best float, %) | Laptop CPU | Laptop GPU | Orin CPU | Orin GPU |
|---|---|---|---|---|
| GR00T N1.6 | 84 vs. 86 | 82 vs. 88 | 86 vs. 84 | 78 vs. 88 |
| π₀ | 78 vs. 84 | 72 vs. 82 | 82 vs. 82 | 78 vs. 82 |

The paper now says that the gate screens for numerical errors and does not certify behavior. On the laptop its frames come from LIBERO, so it is not independent of the evaluation suite. Pooled over four processors and the three policies other than SmolVLA, INT8 succeeds in 518 of 600 episodes and PyTorch in 529, a difference of −1.8 points with an approximate 95% interval of −5.6 to +1.9. This interval ignores pairing and task clustering, and we have not analyzed paired outcomes, so we claim neither a loss nor equivalence.

Changed: Sections III-D, IV-D, IV-G; Table I.

## Other points of the review

- Related work: FoldQuantVLA, VLAQuantBench, QuantVLA, QuaRot, and tritonBLAS are now cited. FoldQuantVLA is named as the closest treatment of policies, and the paper says that we do not compare with it experimentally.
- Novelty: the first contribution now names the quantization techniques as established and claims their integration.
- Energy: absolute joules are no longer compared between the laptop and the Orin, whose sensors cover different parts of the system.
- Abstract: the 0.33-point bound refers to vision and language scores, and the loss of up to 10 points in robot success stands next to it.

## Questions for the author (not part of the letter)

1. Precision and device placement of `torch.compile` for GR00T N1.6 and π₀ on the laptop GPU.
2. How PyTorch obtained the LIBERO rates in Fig. 2b (GR00T 88%, π₀ 80%) despite the OOM.
3. The CNNs and targets whose tuned schedules produced the rules.
4. Whether gate frames overlap the 50 episodes, and which data selected the FP32 exceptions.
5. Per-episode logs, for a paired analysis.
6. Operand signedness on Arm `sdot`, dimensions not divisible by the Hadamard block, and the SmolLM2 sequence length.
7. Experiments E1–E3 in `experiment-protocol.md`.
