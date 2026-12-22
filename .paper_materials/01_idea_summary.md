# Idea Summary & Contributions

Source: `others/raw_outputs/draft_from_claude.tex` (numbers, formulas) and `images/` (results). Claims marked [NLM] need confirmation from NotebookLM before they go into the Introduction or Related Work.

## Title
EdgeForge-TVM: One TVM-based Compiler for Edge Inference of CNNs, Language Models and Robot Policies on Edge CPUs and GPUs

## Problem
An edge device often has to run very different networks: detectors, segmenters, a small language model and vision-language-action (VLA) robot policies with billions of parameters, all at batch size one. At batch 1 the matrix products are bound by memory traffic (the 3.3 B-parameter pi0 reads about 13 GB of float32 weights per action chunk). INT8 cuts that traffic by 4x and enables VNNI / Arm sdot / INT8 tensor cores. Existing tools leave INT8 to the user:
- PyTorch 2 compiles well for GPUs, but has no INT8 path on x86 CPUs that uses VNNI for dynamic transformer activations. [NLM]
- ONNX Runtime's quantizers lose accuracy on transformers. [NLM, ORT is not in the notebook: state as our observation only if the tables support it]
- TVM needs hours of schedule search per model and per machine (Ansor, MetaSchedule). [NLM]

## Research question
Can one compiler make INT8 the default for CNNs, a language model and robot policies on x86 CPUs, Arm CPUs and NVIDIA GPUs, without a tuning database and without losing accuracy?

## Approach (EdgeForge-TVM, on Relax IR of Apache TVM)
1. Static uint8 x int8 convolutions from QDQ models (VNNI-packed weights, restored clamps, per-layer float exceptions).
2. Dynamic per-row INT8 matrix products with a block Hadamard rotation (blocks <= 64), no calibration data.
3. Hand-written kernels: AVX-VNNI GEMM (73% of VNNI peak), INT8 attention (centered keys), tensor-core INT8 GEMMs under CUDA graphs, vectorized exp/erf.
4. Graph rewrites: multi-level RoIAlign, multi-scale deformable attention, bilinear resize.
5. 25 schedule rules mined from MetaSchedule-tuned schedules, in TVM's default scheduler (replace 11-19 h tuning per CNN).
6. Runtime and gate: one folder (model.so, weights.bin, manifest, 5-6 MB C++ runner), no Python on device; an accuracy gate (VLA: cosine >= 0.99 per action chunk of 16 frames against PyTorch FP32).

## Contributions (as in the draft; to be tightened)
1. The passes, kernels and schedule rules that make one compiler the fastest of those compared on 13 models without tuning, each with a measured effect, and a self-contained artifact that deploys by copying one folder.
2. A comparison with ONNX Runtime FP32, torch.compile and PyTorch FP32 on the CPU and GPU of a laptop and of a Jetson AGX Orin: latency, energy, memory, model size and accuracy on published benchmarks, plus closed-loop LIBERO.

## Headline results (see 02_experimental_log.md)
- Faster than the best other framework on all 13 models on all four processors.
- Geometric-mean speed-up: 2.61x (laptop CPU), 1.23x (laptop GPU), 2.68x (Orin CPU), 2.41x (Orin GPU).
- Energy follows latency; RAM and artifact size shrink; accuracy within 0.33 points of FP32 on published benchmarks.

## Limitations to state
- pi0 loses 6-10 points of LIBERO success on the laptop (CPU 78% vs 84%, GPU 72% vs 82%).
- Mask R-CNN on the Orin GPU is only 1.01x faster (host-side NMS and mask pasting on Arm cores).
- SmolVLA's INT8 gate cosine is 0.989 (laptop) and 0.986 (Orin), just below 0.99.
- NPUs only through a BYOC plugin interface; not evaluated. Other engines (TensorRT, TFLite, MNN) not compared.

## Open points for the author
- Venue and anonymity (guideline file vs draft header).
- Draft cites Jacob et al., QuaRot and Triton, which are absent from `refs.bib`.
