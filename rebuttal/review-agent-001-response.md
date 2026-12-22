# Response to REVIEW-AGENT-001 (draft)

Items marked **[AUTHOR]** need data that is not in the repository. Resolve them before sending.

## REVIEW-AGENT-001-C1: laptop-GPU baselines and OOM handling (partly resolved)

> Which exact engine and precision produced each laptop-GPU latency ratio and LIBERO reference for GR00T N1.6 and π₀, and how were OOMs handled in each aggregate? How do the main results change against matched ORT QDQ and optimized TensorRT FP16/BF16 baselines?

**Response.** For GR00T N1.6 and π₀ on the laptop GPU, ORT FP32 and PyTorch FP32 ran out of memory in the latency runs, so the ratios of 1.49× and 1.78× are relative to `torch.compile` alone. The ORT and PyTorch aggregates in Table II exclude both models and cover the other 11. Without the two models, the laptop-GPU geometric mean of Table I falls from 1.23× to 1.17×, which we now report. We have not measured ORT QDQ or TensorRT FP16/BF16 baselines. We now state this limitation and no longer label `torch.compile` as FP32 in the table notes.

The memory measurements show that `torch.compile` occupies about 6–7 GB of GPU memory for these policies, less than their FP32 weights, so it does not hold the full FP32 model on the device. Section IV-A now states this and limits the PyTorch success rates in Fig. 2b to accuracy references.

- **[AUTHOR]** Exact precision of `torch.compile` for these two models (not recorded in the repository).
- **[AUTHOR]** Configuration of the PyTorch LIBERO runs in Fig. 2b (GR00T 88%, π₀ 80%), given the reported OOM.
- **[AUTHOR]** New experiment: ORT INT8 on the same QDQ exports, and TensorRT FP16/BF16 and INT8 on a CNN and a VLA subset.

**Revision.** Section IV-A: "Their gains in Table I therefore use `torch.compile` alone, and the ORT and PyTorch aggregates in Table II cover the other 11 models." Section IV-B: "Without these two models, for which only one baseline runs, the laptop-GPU mean is 1.17×." Section IV-D: "no baseline is quantized, and the comparison omits TensorRT and matched FP16 or BF16 builds, so the gains combine INT8 and compiler effects."

## REVIEW-AGENT-001-C2: derivation and generalization of the 25 rules (needs experiments)

> Which models and targets were used to derive the 25 rules, and on genuinely held-out workloads how do their compilation time and same-precision latency compare with stock TVM and MetaSchedule? Which gains remain when the graph rewrites and runtime are held fixed?

**Response.** The rules encode transformations shared by MetaSchedule-tuned CNN schedules, whose tuning took 11–19 h per CNN. The Orin CPU required additional Arm rules, which we now list. We have no same-precision comparison with stock TVM or MetaSchedule and no held-out evaluation, so we narrowed the claim to the 13 evaluated models. The new Table III and Section IV-E collect the available component measurements (rotation, FP32 exceptions, two graph rewrites, and one vectorized kernel). They isolate single components, not their end-to-end contribution, and the text says so.

- **[AUTHOR]** List of the models and targets whose tuned schedules were used.
- **[AUTHOR]** New experiment: stock TVM vs. 25 rules vs. MetaSchedule with identical graph, precision, and runtime, including held-out models; report latency and compile time.
- **[AUTHOR]** New ablation: EdgeForge FP32, then INT8 with and without rotation and custom kernels.

**Revision.** Section III-D: "The Orin CPU required additional Arm rules for `sdot` tensorization, the register tile, and column blocking." Section IV-D: "we compare the schedule rules neither with stock TVM nor with MetaSchedule at equal precision, and we do not test them on held-out models. The results show that the rules suffice for the 13 evaluated models, not that they match tuned schedules or generalize." The conclusion carries the same scope.

## REVIEW-AGENT-001-C3: status of the accuracy gate (mostly resolved)

> Is the 0.99 cosine gate a hard acceptance criterion, and which reported builds failed it or required FP32 exceptions? Were the gate inputs and exception-selection data disjoint from the final evaluation, and what do the paired rollout outcomes show about how often a passing build still loses task success?

**Response.** The gate is a hard criterion for deployment. SmolVLA fails it (0.989 on the laptop, 0.986 on the Orin) and is now identified as a diagnostic result. TopFormer keeps its first six convolutions in FP32, and π₀ keeps five input and output projections in FP32. The laptop gate uses 16 LIBERO frames, so it is not independent of the evaluation suite. GR00T N1.6 and π₀ pass on both machines, yet six of their eight builds trail the best floating-point baseline by 2–10 points:

| Policy | Laptop CPU | Laptop GPU | Orin CPU | Orin GPU |
|---|---|---|---|---|
| GR00T N1.6 (INT8 vs. best float, %) | 84 vs. 86 | 82 vs. 88 | 86 vs. 84 | 78 vs. 88 |
| π₀ (INT8 vs. best float, %) | 78 vs. 84 | 72 vs. 82 | 82 vs. 82 | 78 vs. 82 |

Values are read from the LIBERO plots; the text states 78 vs. 84, 72 vs. 82, and 78 vs. 88 explicitly.

Section IV-D now reports uncertainty. Pooled over four policies and four processors, INT8 succeeds in 706 of 800 episodes (88.3%) and PyTorch in 721 (90.1%), a difference of −1.9 points with an approximate 95% interval of −4.9 to +1.2 points. The interval treats episodes as independent and ignores pairing and task clustering, so we claim neither a loss nor equivalence.

- **[AUTHOR]** Confirm that SmolVLA is not presented as a deployable build.
- **[AUTHOR]** Whether gate frames overlap the 50 evaluation episodes, and which data selected the FP32 exceptions.
- **[AUTHOR]** Per-episode logs for paired INT8/float outcomes.

**Revision.** Section III-D: "The gate is a hard criterion: a build that fails it is not accepted for deployment." Section IV-D: "GR00T N1.6 and π₀ pass on both machines, yet six of their eight builds trail the best floating-point baseline, by 2–10 points. [...] We report SmolVLA for diagnosis, not as an accepted build. The gate frames on the laptop also come from LIBERO, so the gate is not independent of the evaluation suite."

## Related wording changes

- Abstract: the 0.33-point bound now refers to "vision and language scores".
- Introduction: the FP32 weight size of π₀ is now the measured 9.9 GB export, consistent with Section IV-C (previously 13 GB, derived from the parameter count).
- Section IV-C: the artifact-size range is 2.0–4.0× over all four processors; Table I lists the laptop CPU build.
- Section III-B: the calibration-free property is limited to dynamic matrix products, "unlike the static QDQ path".
