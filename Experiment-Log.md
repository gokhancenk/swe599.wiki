# Experiment Log

## Phase 1 — Identity-Matched Pilot Benchmark (`N = 20`, Nov 22, 2026)
- **Dataset:** 20 clips (11 AI Avatars across 6 commercial engines + 9 authentic controls, 7 unique speakers).
- **Preprocessing:** Confidence-prioritized MTCNN (`224x224`, 25% margin), capture rate **159/160 frames (99.4%)**.
- **Environment:** Google Colab NVIDIA Tesla T4 (16 GB VRAM).

### Legacy Open-Source Zero-Shot Results (2023–2024 Checkpoints)
| Model | Modality | Acc (@0.50) | Precision | Recall | F1 | ROC-AUC | Mean Real P(Fake) | Mean Fake P(Fake) | Latency (s/clip) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `SigLIP2_2D` | 2D Image (8 frames) | 35.0% | 0.000 | 0.000 | 0.000 | 0.424 | 0.203 | 0.027 | 0.117 |
| `ViT_2D` | 2D Image (8 frames) | 40.0% | 0.444 | 0.364 | 0.400 | 0.343 | 0.540 | 0.366 | 0.103 |
| `ViTv2_2D` | 2D Image (8 frames) | 50.0% | 0.556 | 0.455 | 0.500 | 0.475 | 0.482 | 0.443 | 0.106 |
| `VideoMAE_B` | 3D Video (16 frames) | 40.0% | 0.000 | 0.000 | 0.000 | 0.576 | 0.109 | 0.068 | 0.137 |
| `VideoMAE_L` | 3D Video (16/32 frames) | 50.0% | 1.000 | 0.091 | 0.167 | 0.364 | 0.007 | 0.094 | 0.977 |

**Key Phase-1 Takeaways:**
1. Severe domain shift: 4/5 legacy detectors assign higher mean fake probability to authentic human clips than to commercial AI avatars.
2. Overlay sensitivity: Channel logos/subtitles inside `v04_a` and `v04_b` caused extreme false positives on `SigLIP2_2D`.

---

## Phase 2 — 100-Clip Expansion & 2025 SOTA Benchmark (In Progress)

### Exp-2.0 — Early 2025 SOTA Validation on Pilot Clips (`N = 19`, Nov 30, 2026)
> Executed via `swe599 evaluate --models all` on Colab T4 (`v11` excluded pending re-trim; MTCNN capture `151/152 = 99.3%`).

| Model | Family | Clips | Acc@0.50 | F1@0.50 | ROC-AUC | Real Mean | Fake Mean | Latency (s/clip) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **D3 (ICCV'25)** *(orig. T2V `-vol`)* | 2025 SOTA | 19 | 42.1% | 0.593 | `0.1667` *(inv: **0.8333**)* | `vol = 0.4475` | **`vol = 0.8275`** | 0.382 |
| **ReStraV (NeurIPS'25)** *(zero-shot)* | 2025 SOTA | 19 | **63.2%** | **0.696** | **0.6111** | `90.54°` | **`92.57°`** | **0.184** |
| `SigLIP2_2D` | Legacy 2024 | 19 | 36.8% | 0.000 | 0.4111 | 0.1851 | 0.0287 | 0.097 |
| `ViT_2D` | Legacy 2024 | 19 | 47.4% | 0.500 | 0.4111 | 0.5164 | 0.4277 | 0.087 |
| `ViTv2_2D` | Legacy 2024 | 19 | 52.6% | 0.526 | 0.4444 | 0.4856 | 0.4427 | 0.088 |
| `VideoMAE_B` | Legacy 2024 | 19 | 36.8% | 0.000 | 0.5111 | 0.1766 | 0.0923 | 0.118 |
| `VideoMAE_L` | Legacy 2024 | 19 | 47.4% | 0.000 | 0.3889 | 0.0146 | 0.0075 | 0.834 |

**Key Hypothesis to Re-Verify on Full 100-Clip Dataset (*D3 Talking-Head Polarity Inversion*):**
- Original D3 (ICCV 2025) assumes general text-to-video scenes (Sora/Runway) are temporally *over-smoothed* (`AI volatility < Real volatility`).
- On stabilized **talking-head commercial AI avatars**, the opposite occurs: real speakers exhibit smooth, physically coherent facial motion (`volatility = 0.4475`), whereas commercial AI avatars exhibit **~1.85× higher second-order latent jitter (`volatility = 0.8275`)** — yielding **0.8333 zero-shot ROC-AUC** under talking-head polarity (`+volatility`).
- **ReStraV (DINOv2)** independently agrees (`Fake 92.57° > Real 90.54°`, zero-shot **0.6111 ROC-AUC**, outperforming all 5 legacy baselines).
- **Action item:** Validate polarity consistency across all ~100 clips and per generator (HeyGen, Synthesia, VEED, Higgsfield, Seedance, Creatify).

### Phase-2 Experiment Tracker
| Experiment | Target Clips | Methods | Status |
|---|---|---|---|
| **Exp-2.0** 2025 SOTA Pilot Sanity Check | 19–20 clips | D3 (ICCV'25), ReStraV (NeurIPS'25) vs. Legacy 5 | **Completed (Nov 30)** |
| **Exp-2.1** Dataset Expansion | 50 AI Avatars + 50 Authentic Twins (~100 clips) | Manifest-driven `yt-dlp` + FFmpeg + MTCNN verification | In Progress |
| **Exp-2.2** 2025 SOTA Full Benchmark | ~100 clips | D3 (ICCV'25), ReStraV (NeurIPS'25), Effort (ICML'25), DeMamba | Planned |
| **Exp-2.3** Avatar Forensics Fusion | ~100 clips (5-Fold Speaker-Disjoint CV) | ReStraV 21-D + D3 second-order dynamics + facial/frequency cues | Planned |
| **Exp-2.4** Robustness Perturbations | ~100 clips | H.264 CRF 23/32/40 + resolution downscaling | Planned |
