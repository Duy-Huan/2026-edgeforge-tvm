# Experiments that decide the next review

Put raw results in `others/raw_outputs/` as CSV. Nothing here has been run; no number in the paper comes from this file.

## E1. Schedule rules at fixed precision (answers C2, highest priority)

Hold graph, precision, hand-written kernels, runtime, and thread pinning fixed. Change only the scheduler.

| Arm | Scheduler |
|---|---|
| A | Stock TVM default schedule |
| B | 25 rules |
| C | MetaSchedule, budget equal to the build time of B |
| D | MetaSchedule, full budget (11–19 h per CNN previously) |

- **Derivation set:** list the models and targets whose tuned schedules produced the rules. Freeze the rules (commit hash) before testing.
- **Seen models:** ResNet-50, YOLOv8n.
- **Held-out:** at least one CNN and one transformer never used for the rules, plus ResNet-50 at an unseen input resolution.
- **Precisions:** INT8, and FP32 if the graph passes allow it.
- **Targets:** laptop CPU and Orin GPU first; the other two if time permits.
- **Also log:** fraction of runtime in rule-scheduled, hand-written, and other kernels. If hand-written kernels dominate a model, that model says little about the rules.

Decision rule, fixed in advance: report B/D and B/A for every model, including losses.

## E2. Matched-precision baselines (answers C1)

| Target | Baseline | Models |
|---|---|---|
| Laptop CPU, Orin CPU | ONNX Runtime INT8 on the same QDQ files | All CNNs with QDQ exports |
| Laptop CPU | ONNX Runtime dynamic INT8 | ViT-S/16, SmolLM2 |
| Orin GPU, laptop GPU | TensorRT FP16 and INT8 | ResNet-50, YOLOv8n, one VLA policy |
| Laptop GPU | `torch.compile` FP16, dtype and device placement logged | GR00T N1.6, π₀ |

Report accuracy for every INT8 baseline, since a faster but less accurate baseline is not matched.

## E3. Stack ablation (answers C1 and C2)

EdgeForge FP32 → + graph rewrites → + INT8 → + rotation → + hand-written kernels → + rules. Use ResNet-50, SmolLM2, and π₀ on the laptop CPU and Orin GPU. Report end-to-end latency at each step.

## E4. Paired LIBERO analysis (answers C3)

Existing rollouts are enough if per-episode logs survive. Export one row per episode: `policy, processor, framework, task_id, episode_id, seed, success`. Then report discordant pairs, an exact McNemar test, and a bootstrap interval clustered by task. State whether gate frames overlap the evaluation episodes.

## Measurement rules

- At least 5 independent process launches per cell; report median and range. This matters most for gains of 1.01–1.04×.
- Latency CSV: `model, target, framework, precision, scheduler, run_id, latency_ms, compile_s, tuning_s, gpu_mem_mb, dtype, device_placement, commit`.
- Record OOM as `OOM`, never as a blank or a speedup.
