# Experimental Log

Numbers are copied from `others/raw_outputs/draft_from_claude.tex`; items marked (fig) were also checked against `images/`. Per-model tables of the draft (`tables/merged-*.tex`) are not in the repo, so per-model values must be read from the figures.

## Setup
- Laptop: Intel i9-14900HX (8 performance cores), RTX 5070 Laptop GPU (8 GB, 55 W, mains power).
- Jetson AGX Orin 64 GB (MAXN, JetPack 6): 12 Cortex-A78AE cores, 16-SM Ampere GPU, shared DRAM.
- 13 models on both machines, batch 1, no tuning database.
  - Vision (8): YOLOv8n, ResNet-50, ViT-S/16, FaceNet, DeepLabV3+, TopFormer, RT-DETR, Mask R-CNN.
  - Language (1): SmolLM2.
  - Robot policies (4): TurboVLA, SmolVLA, GR00T N1.6, pi0.
- Baselines: CPU: ONNX Runtime FP32, torch.compile, PyTorch FP32. GPU: ONNX Runtime CUDA FP32, torch.compile, PyTorch FP32. Float32 GR00T and pi0 do not fit the laptop GPU's 8 GB (OOM).
- Measurement: each framework in its own process; median latency after >= 2 s warm-up (VLA: one action chunk); energy over >= 3 s (laptop: RAPL, plus NVML for GPU; Orin: INA3221 whole module); memory: peak resident set (VmHWM, 20 ms polling), laptop GPU memory via NVML.
- Accuracy: developers' published benchmarks on full validation sets; closed-loop LIBERO-Object (10 tasks x 5 episodes, same initial states and noise for every framework).

## Latency (speed-up of EdgeForge-TVM INT8 over the best other framework)
| Processor | Range | Geometric mean |
|---|---|---|
| Laptop CPU | 1.84-3.53x | 2.61x |
| Laptop GPU | 1.02-1.78x | 1.23x |
| Orin CPU | 2.02-3.56x | 2.68x |
| Orin GPU | 1.01-3.94x | 2.41x |

- Laptop CPU: largest gains pi0 3.53x, GR00T 3.35x; smallest TopFormer (first six convs kept in float) (fig: gains).
- Laptop GPU: torch.compile is strong on SmolLM2, TurboVLA and the vision models except TopFormer (1.02-1.30x); the three large policies gain 1.49-1.78x.
- Closest cell: Mask R-CNN on the Orin GPU, 201 ms vs 203 ms (torchvision); backbone alone 2.1x faster.
- Against each framework (geometric mean over models, fig: summary), latency ratio framework / EdgeForge-TVM:

| | ORT | torch.compile | PyTorch |
|---|---|---|---|
| Laptop CPU | 2.9x | 3.3x | 3.6x |
| Laptop GPU | 2.5x (2 OOM) | 1.4x | 3.1x (2 OOM) |
| Orin CPU | 2.7x | 4.1x | 5.6x |
| Orin GPU | 2.6x | 3.6x | 5.3x |

## Energy
- Less energy than best other framework: 1.82-3.53x (laptop CPU, mean 2.54x), 1.01-1.75x (laptop GPU, 1.26x), 2.20-3.70x (Orin CPU, 2.72x), 1.31-3.70x (Orin GPU, 2.46x).
- pi0 action chunk: 94.6, 10.4, 101.5, 10.3 J on the four processors (laptop CPU, laptop GPU, Orin CPU, Orin GPU).
- On the laptop GPU the feeding CPU still spends 35-49% of the energy.

## Memory and size
- CPU RAM: 3.0-9.9x less than the leanest other framework on the laptop (all 13); 1.8-6.3x on 12 of 13 on the Orin (geometric mean 2.9x).
- pi0 on CPU: 2.7 GB vs 10.9 GB (ORT) and 20.6 GB (PyTorch) on the laptop. Small CNNs 36-50 MB.
- GPU: laptop process RAM 185-471 MB; Orin 141 MB-2.9 GB, 1.9-6.3x less (4.4x mean). On the Orin the GPU buffers are in process RAM (shared DRAM).
- Artifact size: 2.0-4.0x smaller than float32 ONNX (geometric mean 3.2-3.3x); pi0 2.5 GB vs 9.9 GB.
- GR00T and pi0 run in 3.0-3.1 GB on the laptop GPU where float32 does not fit.

## Accuracy
- Published benchmarks, difference to PyTorch FP32 (fig: accuracy, summary): within 0.21 points (laptop) and 0.33 (Orin) on nine vision metrics (largest: TopFormer mIoU, about -0.2); SmolLM2 within 0.33 (HellaSwag, ARC-e, PIQA); float frameworks agree to 0.06.
- Mean benchmark deltas over models (fig: summary): -0.04, -0.07, -0.07, -0.06 for the four processors.
- LIBERO-Object (50 episodes): CPU within one episode of the best float framework except pi0 laptop (78% vs 84%); GPU trails by 1-5 episodes (one standard error 4-7 points); largest gaps pi0 laptop GPU 72% vs 82%, GR00T Orin GPU 78% vs 88%.
- Mean LIBERO delta vs PyTorch FP32 (fig: summary): -2.0, -3.5, +1.0, -3.0 points.
- Gate: GR00T and pi0 pass on both machines (pi0 cosine 0.991 on laptop, needs five input/output projections in float32). SmolVLA 0.989 / 0.986 (below 0.99); LIBERO 96% vs 98% (CPU).

## Ablation-type effects reported in the text
- TopFormer: keeping first six convs in float raises pixel agreement 87.3% -> 96.5%.
- Hadamard rotation: SmolLM2 top-1 token agreement 86.6% -> 94.6%; GR00T action error 0.37 -> 0.044.
- VNNI GEMM reaches 73% of VNNI peak; vectorized SiLU on 160x160x32: 334 us -> 64 us.
- Graph rewrites: Mask R-CNN RoIAlign 161 -> 12 ms; TopFormer bilinear resize 16.7 -> 3.96 ms; RT-DETR deformable attention loses nine transposes and nine grid samples.
- Rules: MetaSchedule took 11-19 h per CNN; 25 rules replace it.

## Supplement read from `images/result/` (added 2026-12-22)
"~" marks values read off a log axis (approximate; do not quote as measurements). Other values are printed in the image.

- Whole-model EdgeForge-TVM INT8 latency (`latency`, `orin_latency`):

| Model | Laptop CPU | Laptop GPU | Orin CPU | Orin GPU |
|---|---|---|---|---|
| Mask R-CNN | ~360 ms | ~48 ms | ~1,190 ms | 201 ms (draft text) |
| TopFormer | ~9 ms | ~11 ms | ~21 ms | ~13 ms |

- Two models outside the paper's 13 appear in the Orin plots (gain over the best other framework, `orin_latency`, `orin_energy`):

| Model | Latency CPU | Latency GPU | Energy CPU | Energy GPU |
|---|---|---|---|---|
| DeepLabV3 | 2.87x | 2.58x | 2.52x | 2.61x |
| GPT-2 | 2.10x | 2.18x | 2.07x | 2.11x |

- Rollouts, simulated time of the last frame, all marked success, same instruction per policy on both machines. The Orin image does not say whether the CPU or the GPU ran the policy.

| Machine (image) | TurboVLA | SmolVLA | GR00T N1.6 | pi0 |
|---|---|---|---|---|
| Laptop CPU (`policies`) | 6.5 s | 6.2 s | 7.7 s | 5.8 s |
| Orin (`policies_orin`) | 7.0 s | 6.2 s | 7.2 s | 5.8 s |

- `qualitative_gpu` vs `qualitative` (CPU), same inputs: ResNet-50 44% on both; ViT-S/16 top-1 76% vs 75%; FaceNet cosine 0.76 on both; SmolLM2 picks the same ending; RT-DETR person 0.95 on both, skis 0.85 vs 0.84. Mask R-CNN differs slightly: the CPU image shows a "cup" label that the GPU image does not.

### Not recorded (author to supply)
Searched: the result images, the text files of the repo, and the original draft (`git show 957d48f:others/raw_outputs/draft_from_claude.tex`, lines 195-222).
- Device of the operator timings (RoIAlign 161 -> 12 ms, resize 16.7 -> 3.96 ms, SiLU 334 -> 64 us): ____. The whole-model latencies above do not identify it, since 12 ms and 3.96 ms fit within every processor's total.
- Definition of the GR00T "action error" (0.37 -> 0.044; e.g. relative L2, MAE, or 1 - cosine), and its reference and sample count: ____.

## Figures available in `images/`
| File | Content | Suggested use |
|---|---|---|
| `system/teaser` | 13 models, pi0 latency/energy/memory, pipeline | Fig. 1 |
| `system/overview` | pipeline: ONNX, rewrites, INT8, rules, artifact, gate | Method |
| `result/summary` | dot plots of latency, energy, RAM, size, accuracy, LIBERO per processor | Experiments overview |
| `result/gains` | per-model speed-up and energy saved, laptop | Latency and energy |
| `result/accuracy` | benchmark delta and LIBERO success | Accuracy |
| `result/tradeoff`, `orin_tradeoff` | accuracy vs latency | Accuracy |
| `result/latency, energy, memory, size` and `orin_*` (+ `_13`) | per-machine bars | Experiments |
| `result/scaling`, `summary_models` | not yet inspected | to be checked |
| `result/policies`, `policies_orin`, `qualitative`, `qualitative_gpu` | closed-loop frames, example outputs | Appendix |

## Inconsistencies to resolve
- Draft Introduction says "3.4-4x less RAM" for pi0 (teaser), the abstract says "3.0-9.9x" over all models: different scopes, keep them separate.
- Draft abstract says "fastest on every model", but Mask R-CNN on the Orin GPU is 1.01x: wording must stay "fastest, by 1.01x at the narrowest".
