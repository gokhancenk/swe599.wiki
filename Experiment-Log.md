# Experiment Log

All final numbers below are verified directly against `results/v4_roi_results/` (`N = 83` clips, `31` identity-matched speakers, `41` YouTube videos, deterministic 5-fold `GroupKFold` in `data/manifest.folds.csv`).

---

## Final Verified Benchmark (`v4_roi_results`, `N = 83`, Dec 20, 2026)

### Dataset & Preprocessing Summary
- **Clips:** **83 silent MP4 clips** (**43 AI avatars**, **40 real speakers**); mean duration `10.3 s` (avatars) vs. `8.2 s` (real).
- **Speakers:** **31/31 paired speakers** (every speaker appears in both real and AI avatar classes; 0 unpaired).
- **ROI Corrections:** Six picture-in-picture clips (`v46`, `v52`, `v67`, `v73`, `v74`, `v75`) were re-trimmed with normalized `box:` ROI crops (and start-time trims for `v73` and `v75`) so real webcam overlays are excluded prior to MTCNN.
- **MTCNN Face Capture (`224x224`, 25% margin):** **660/664 (99.4%)** for 8-frame 2D images (4 center-crop fallbacks), **415/415 (100%)** for 16-frame and 32-frame temporal anchor detections. Visually verified via both `mtcnn_verification_grid.png` and `temporal_32_grid.png`.

### Individual Detection Results (`N = 83`, fixed `0.50` threshold)

| Model | Family | Acc@0.50 (%) | Precision | Recall | F1 | ROC-AUC | 95% Speaker CI | Paired Wins (/31) |
|---|---|---:|---:|---:|---:|---:|---|---:|
| **D3 (avatar direction, `+vol`)** | 2025 Temporal | 54.2 | 0.857 | 0.140 | 0.240 | **0.6541** | `[0.530, 0.767]` | **24 / 31** |
| `VideoMAE Base` | Legacy 2024 | 50.6 | 1.000 | 0.047 | 0.089 | 0.5779 | `[0.475, 0.671]` | 18 / 31 |
| `ReStraV-based mean angle` | 2025 Temporal | 57.8 | 0.559 | 0.884 | 0.685 | 0.5645 | `[0.457, 0.670]` | 16 / 31 |
| `VideoMAE Large` | Legacy 2024 | 50.6 | 0.583 | 0.163 | 0.255 | 0.5419 | `[0.432, 0.647]` | 15 / 31 |
| `Effort (FaceForensics++)` | 2025 Spatial | 49.4 | 0.571 | 0.093 | 0.160 | 0.5384 | `[0.418, 0.650]` | 16 / 31 |
| `ViT (v2)` | Legacy 2024 | 53.0 | 0.556 | 0.465 | 0.506 | 0.5273 | `[0.433, 0.627]` | 18 / 31 |
| `Effort (GenImage)` | 2025 Spatial | 51.8 | 0.520 | 0.907 | 0.661 | 0.4872 | `[0.347, 0.623]` | 15 / 31 |
| `DeMamba (GenVideo-100K)` | 2025 Spatio-Temp | 54.2 | 0.531 | 1.000 | 0.694 | 0.4663 | `[0.352, 0.566]` | 13 / 31 |
| `ViT` | Legacy 2024 | 41.0 | 0.425 | 0.395 | 0.410 | 0.4360 | `[0.340, 0.534]` | 16 / 31 |
| `SigLIP2` | Legacy 2024 | 48.2 | 0.500 | 0.023 | 0.044 | 0.3831 | `[0.291, 0.493]` | 12 / 31 |
| `D3 (original direction, -vol)` | 2025 Temporal | 45.8 | 0.487 | 0.860 | 0.622 | 0.3459 | `[0.233, 0.470]` | 7 / 31 |

> Note: Classifying every clip as fake gives `F1 = 0.683`. `DeMamba` flagged `43/43` avatars and `38/40` real clips (`F1 = 0.694`, `ROC-AUC = 0.4663`). Mean D3 volatility was **0.709** for AI avatars vs. **0.531** for real clips.

---

### 5-Fold Speaker-Disjoint Fusion Results (`GroupKFold`, `31` Speakers)

#### Out-of-Fold ROC-AUC Across Feature Sets and Classifiers
| Feature Set (Dim) | LR | MLP | RF |
|---|---:|---:|---:|
| D3 dynamics (6) | **0.6500** | 0.5919 | 0.6459 |
| ReStraV-based (22) | 0.4820 | 0.6017 | 0.4645 |
| Temporal: ReStraV + D3 (28) | 0.5012 | 0.6343 | 0.5953 |
| Temporal with FFT & pixel cues (33) | 0.4930 | 0.5663 | 0.5860 |
| Spatial & temporal: D3 vol + Effort FF++ (2) | 0.6081 | 0.6087 | 0.6119 |
| Spatial & temporal: 6 D3 + Effort FF++ (7) | 0.6483 | 0.5913 | 0.6424 |

#### Spatial & Temporal Fusion at Fixed `0.50` Threshold
| Model | Accuracy (%) | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| 2-feature LR | 57.8 | 0.600 | 0.558 | 0.578 | 0.6081 |
| 2-feature MLP | 61.4 | 0.657 | 0.535 | 0.590 | 0.6087 |
| **2-feature RF** | **66.3** (`55/83`) | **0.703** | 0.605 (`26/43`) | 0.650 | 0.6119 |
| **7-feature LR** | 63.9 (`53/83`) | 0.651 | **0.651** (`28/43`) | **0.651** | 0.6483 |
| 7-feature MLP | 59.0 | 0.622 | 0.535 | 0.575 | 0.5913 |
| 7-feature RF *(demo model)* | 60.2 (`50/83`) | 0.609 | **0.651** (`28/43`) | 0.629 | 0.6424 |

> Local CPU replay with saved folds and features reproduced `LR` and `RF` identically; `MLP` ROC-AUC differed locally by up to `0.012`.

---

### Generator ROC-AUC Breakdown (Against All 40 Real Clips)

| Tool Group (`n`) | D3 (avatar) | Effort FF++ | ReStraV-based | Fusion 7D RF |
|---|---:|---:|---:|---:|
| HeyGen (`n=28`) | 0.614 | 0.552 | 0.515 | **0.644** |
| Synthesia (`n=4`) | 0.456 | 0.506 | **0.700** | 0.356 |
| VEED AI (`n=3`) | **0.942** | 0.650 | 0.500 | 0.917 |
| Seedance 2.5 (`n=3`) | 0.658 | 0.225 | **0.692** | 0.408 |
| Higgsfield (`n=2`) | 0.725 | **0.938** | 0.600 | 0.775 |
| Other (`n=3`: Captions.ai, Creatify Aurora 2, Tagshop.ai) | **0.950** | 0.392 | 0.758 | 0.883 |

> Small tool groups (`n = 2–4`) are exploratory; `28/43` avatars come from HeyGen.

---

## Key Takeaways & Limitations
1. **D3 direction reversal:** Unlike general T2V scenes where original D3 expects AI videos to be smoother, avatars in this benchmark showed higher mean volatility (`0.709` vs. `0.531`) for `24/31` speakers, lifting ROC-AUC from `0.3459` to `0.6541`. Because the avatar direction was chosen after inspecting pilot clips included in the final set, validation on unseen speakers is still needed.
2. **Calibration vs. ranking tradeoff:** At `0.50`, `2-feature RF` detects `26/43` avatars (`11/40` false alarms, `66.3%` accuracy) vs. `6/43` (`1/40` false alarms) for D3 alone, while `7-feature RF` vs. `D3` shows no statistically demonstrated AUC gain (`Δ = -0.012`, 95% speaker bootstrap CI `[-0.096, 0.077]`).
3. **Confounders & Future Work:** Some source clips contain edits, frame rates vary across clips (`30` vs. `60` FPS changes the time window covered by 32 frames), and FR-5 (compression/resizing robustness) plus audio-visual lip-sync checks are left for future work.

---

## Historical Milestones (Archived)
- **Phase 1 Pilot (`N = 20`, Nov 22, 2026):** 5 legacy HF checkpoints scored `0.343–0.576` ROC-AUC on 20 pilot clips (7 speakers), motivating Phase-2 dataset expansion and 2025 forensic methods.
- **Exp-2.0 (`N = 19`, Nov 30, 2026):** Early sanity check of D3 and ReStraV on pilot clips first surfaced the D3 polarity reversal hypothesis.
- **v3 → v4 ROI Audit (Dec 20, 2026):** Removed invalid `ElevenLabs` clip `v32` (`84 → 83` clips) and fixed 6 picture-in-picture clips (`v46`, `v52`, `v67`, `v73`, `v74`, `v75`) with normalized `box:` ROI crops; `v4_roi_results` supersedes all earlier runs.
