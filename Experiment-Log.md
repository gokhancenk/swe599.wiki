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
| Experiment | Target Clips | Methods | Status |
|---|---|---|---|
| **Exp-2.1** Dataset Expansion | 50 AI Avatars + 50 Authentic Twins (~100 clips) | Manifest-driven `yt-dlp` + FFmpeg + MTCNN verification | In Progress |
| **Exp-2.2** 2025 SOTA Zero-Shot | ~100 clips | D3 (ICCV'25), ReStraV (NeurIPS'25), Effort (ICML'25), DeMamba | Planned |
| **Exp-2.3** Avatar Forensics Fusion | ~100 clips (5-Fold Speaker-Disjoint CV) | ReStraV curvature + D3 second-order dynamics + facial/frequency cues | Planned |
| **Exp-2.4** Robustness Perturbations | ~100 clips | H.264 CRF 23/32/40 + resolution downscaling | Planned |
