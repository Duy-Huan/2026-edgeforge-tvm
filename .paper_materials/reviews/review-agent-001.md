#Summary

EdgeForge-TVM is a TVM Relax–based compiler that combines static INT8 convolution lowering, dynamic per-row INT8 matrix multiplication with block Hadamard rotation, and 25 deterministic scheduling rules to deploy batch-size-one vision, language, and robot-policy workloads without per-model schedule search. Across 13 models on four CPU and GPU targets, the authors report substantial CPU and Jetson gains against their selected baselines, smaller deployment artifacts, and near-FP32 vision and language benchmark scores. The closed-loop robot-policy results are more mixed: some policies lose up to 10 percentage points of LIBERO-Object success, even when they pass the proposed action-similarity gate.

# Strengths

   ## Technical novelty and innovation
        The main contribution is the integration of quantization, graph rewriting, hardware-specific kernels, and scheduling in one compiler pipeline. Supporting both static QDQ convolutions and dynamic transformer projections across x86, Arm, and NVIDIA GPUs is a meaningful systems contribution, even though the underlying quantization techniques are largely established.
        The deterministic schedule rules and Python-free C++ runner address practical deployment costs beyond kernel latency. The small runtime and single-directory packaging are useful engineering outcomes in their own right.

   ## Experimental rigor and validation
        The evaluation spans two devices, four processor targets, and a heterogeneous model suite. Reporting energy, peak memory, and artifact size alongside latency makes the results more informative for edge deployment than a kernel-throughput study alone.
        The authors measure task-level accuracy and actually run closed-loop policies. They disclose unfavorable outcomes, including the π₀ success drop and Mask R-CNN's 1.01× end-to-end speedup on Orin despite a substantially faster backbone.

   ## Clarity of presentation
        The pipeline diagram distinguishes reused TVM infrastructure from the new components. The dynamic quantization derivation explains how precomputed weight column sums account for the activation offset without a separate correction pass over the weights.
        The Mask R-CNN example makes a useful distinction between accelerating a model component and accelerating the whole application.

   ## Significance of contributions
        Batch-one inference under memory, power, and packaging constraints is an important deployment problem. In particular, making large policies fit on an 8 GB GPU where some FP32 baselines run out of memory is valuable, independently of whether the compiler wins a matched-precision latency comparison.

# Weaknesses

   ## Technical limitations
        The paper establishes that the reported builds do not consult tuning databases, but not that the 25 rules generalize beyond the workloads used to derive them or retain most of the performance of tuned schedules. The rule inventory, precedence, derivation set, and fallback behavior are insufficiently specified.
        The accuracy gate is not a reliable acceptance criterion for closed-loop behavior as presented. Laptop CPU π₀ passes at 0.991 cosine but loses six success points, and some SmolVLA configurations are reported below threshold without a clear distinction between diagnostic and accepted builds.

   ## Experimental gaps
        The baselines show the advantage of the complete INT8 stack over the tested alternatives, but do not isolate the effect of precision, scheduling, graph rewrites, or runtime. The absence of matched ORT QDQ CPU comparisons and optimized FP16/BF16 and INT8 GPU comparisons is especially consequential.
        The 1–4% wins in some cells are difficult to interpret without repeated independent runs and uncertainty estimates. For LIBERO, 50 episodes per policy on one suite provide limited evidence for robustness or equivalence, and the paired rollout design is not reflected in the reported uncertainty.

   ## Clarity and reproducibility
        The laptop-GPU comparison is ambiguous for GR00T N1.6 and π₀. Table I gives finite ratios, Table II explicitly excludes these models for ORT and PyTorch FP32 but not torch.compile, and the accuracy discussion reports a finite π₀ floating-point success rate while Fig. 2 notes OOM. A per-model ledger identifying each successful baseline, its precision, and the source of each reported ratio would resolve this.
        The abstract's “within 0.33 points” statement should explicitly refer to the vision and language benchmarks, not robot-policy success. The paper should likewise distinguish calibration-free scale selection for dynamic linear layers from static QDQ preparation and data-dependent selection of FP32 exceptions.

   ##  Missing comparisons and context
        The paper covers foundational compiler and quantization work, but does not adequately distinguish itself from the closest supplied work on native quantized VLA deployment and tuning avoidance. FoldQuantVLA is particularly relevant because it reports end-to-end quantized policy latency against BF16 TensorRT on Orin; transfer-tuning is relevant because it also reuses prior search effort to reduce deployment cost.

# Detailed Comments

   ## Technical soundness and compiler evaluation
        The orthogonal change of basis and affine offset correction are algebraically sound. The lowering contract needs more detail: the written formulation uses unsigned activations and signed weights, while Arm sdot takes signed operands. Please document the signed recentering and corresponding epilogue correction, and specify CUDA operand signedness, accumulation and rounding behavior, and treatment of projection dimensions not divisible by the Hadamard block size. Cross-target tests against a reference implementation would make these details verifiable.
        Evaluate the rule-based scheduler against stock TVM schedules and MetaSchedule using the same arithmetic and graph wherever possible. Report build time and achieved latency under explicit tuning budgets, including held-out models or shapes and how much target-specific engineering was required. This would test the central scheduling claim more directly than comparing historical search times with final end-to-end speedups.
        An ablation should separate the contribution of quantization from the rest of the stack. A useful starting point is EdgeForge FP32 with the same graph rewrites and runner, followed by INT8 with and without rotation, custom kernels, and CUDA Graph capture where applicable. Report actual INT8 coverage and fallback layers by model and target; an INT8 label alone does not show how much of the workload executes in integer arithmetic.

   ## Experimental evaluation
        Add ORT INT8 on the same QDQ exports where supported, and optimized TensorRT FP16/BF16 and INT8 comparisons on representative NVIDIA workloads. It is not necessary to port all 13 models to every engine, but the matched subset should include representative CNN and VLA workloads. Put OOM and unsupported configurations in separate columns rather than treating them as latency wins, and recompute aggregate ratios over clearly identified comparable cases.
        Provide absolute per-model timings and run-to-run variation, together with CPU affinity and thread counts, GPU precision and graph-capture settings, synchronization points, and timing boundaries. For SmolLM2, separate prefill and decode and state sequence lengths; for VLAs, state the observation-to-action boundary, chunk size, and denoising steps. For energy, state whether idle power is subtracted, distinguish process isolation from the scope of the hardware counters, and avoid treating the RAPL/NVML and Orin module measurements as identical system boundaries.
        For LIBERO, report paired INT8/float outcomes on the matched initial states and noise, per-task results, and paired intervals that account for task clustering, while acknowledging the small number of tasks. Use held-out trajectories to assess the gate and extend rollout coverage beyond LIBERO-Object. The π₀ result already shows that high cosine similarity is not enough to certify behavioral parity; action magnitude, gripper outputs, and errors across action dimensions and chunk steps are worth examining as diagnostics.

   ## Comparison with related work
        Relative to Relay QNN, the extension to dynamic transformer projections in Relax and the breadth of deployment are credible contributions. ZeroQuant and SpinQuant place per-token scaling and rotations in context, so the novelty claim should center on compiler integration and measured deployment rather than on the quantizer itself.
        ROLLER and tritonBLAS select schedules analytically, while transfer-tuning reuses auto-schedules and EdgeForge distills recurring transformations into rules. Their hardware and operator scopes differ, so headline speeds are not directly comparable. The relevant comparison is the trade-off between compilation cost and performance relative to tuned schedules on unseen shapes. Reinking's codec-based Halide work also provides a useful contrast: it generates many quantized GEMM variants from reusable representations and schedules, whereas EdgeForge demonstrates broader end-to-end deployment with more specialized kernels.
        FoldQuantVLA is the closest VLA runtime comparison: it uses calibrated rotation-based quantization and native integer kernels, and measures Orin observation-to-action latency against BF16 TensorRT. That is a stronger floating-point control than those used here, though differing checkpoints, precision choices, and quantized scopes prevent a direct ranking. Ω-QVLA is a relevant comparison for Hadamard-based quantization of the action head, but its storage and accuracy results do not establish runtime gains. ActQuant and OmniModel.cpp provide a complementary C/C++ deployment point with calibrated low-bit backbone weights and protected modules; their reported weight footprints should not be compared directly with EdgeForge's peak runtime memory or artifact size.
        VLAQuantBench shows that the effect of quantizing several components can differ sharply from the effects of quantizing each in isolation, motivating joint testing of FP32 exceptions and more extensive rollouts. GemNav's behavioral checks offer a complementary example of failures missed by ordinary numerical parity checks. Shin's fixed-QDQ study further motivates per-target agreement checks: small changes in aggregate accuracy can mask per-input discrepancies, and a successful BYOC build would not by itself establish that an NPU honored the supplied scales.
        Deeploy is relevant to the broader goal of lightweight compiled inference, but its RV32 MCU/NPU target and memory constraints differ substantially from the laptop and Jetson systems here. It is best treated as complementary prior work, not as a direct throughput baseline.

   ## Broader impact and significance
        Lower memory and energy use can make local inference more accessible, and the compact runtime could reduce deployment friction. The practical contribution would be stronger with a reproducible artifact containing the schedule rules, model and export manifests, precision exceptions, and measurement harness.
        The simulated manipulation rollouts demonstrate feasibility, not physical robot readiness. Lower average latency and high action cosine do not establish control deadlines or dependable behavior; deployment claims should remain bounded by the tested tasks, timing boundaries, and targets.
# Questions for Authors

   - Which exact engine and precision produced each laptop-GPU latency ratio and LIBERO reference for GR00T N1.6 and π₀, and how were OOMs handled in each aggregate? How do the main results change against matched ORT QDQ and optimized TensorRT FP16/BF16 baselines?
   - Which models and targets were used to derive the 25 rules, and on genuinely held-out workloads how do their compilation time and same-precision latency compare with stock TVM and MetaSchedule? Which gains remain when the graph rewrites and runtime are held fixed?
   - Is the 0.99 cosine gate a hard acceptance criterion, and which reported builds failed it or required FP32 exceptions? Were the gate inputs and exception-selection data disjoint from the final evaluation, and what do the paired rollout outcomes show about how often a passing build still loses task success?

# Overall Assessment

I lean weak reject. The paper presents a useful systems integration, and its breadth of deployment, small runtime, and memory results merit attention. However, the current evidence is stronger for the practical value of the packaged INT8 system relative to the tested baselines than for either the quality of the rule-based scheduler or competitiveness against optimized deployment engines. The unresolved OOM comparisons and the mismatch between gate acceptance and closed-loop performance also qualify two prominent claims. A targeted revision with matched-precision baselines, a held-out scheduler evaluation, and auditable paired VLA results would make this a substantially stronger ICML submission.



