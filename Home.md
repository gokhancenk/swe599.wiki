# SWE 599 — Detection of Commercial AI Avatars

> **Boğaziçi University — M.S. in Software Engineering (Fall 2026)**  
> **Student:** Gökhan Cenk Aydın (`2024719132`) · **Advisor:** Assist. Prof. Dr. Berk Gökberk

Welcome to the engineering Wiki for **SWE 599: Detection of Commercial AI Avatars**. This Wiki mirrors the SWE 573 software engineering documentation and verified experimental results of the repository.

## Project Overview
Commercial AI avatar platforms (HeyGen, Synthesia, VEED AI, Seedance 2.5, Higgsfield, Creatify Aurora 2, Captions.ai, Tagshop.ai) create digital twins of real speakers without classical face-swap blending seams.

This project evaluates **5 legacy Hugging Face baselines (2023–2024)** alongside **2025 AI-video forensic methods and face-crop adaptations** (**D3** ICCV 2025, **ReStraV**-based curvature NeurIPS 2025, **Effort** ICML 2025, and **DeMamba**) plus **5-fold speaker-disjoint fusion classifiers** on a verified benchmark of **83 clips (43 AI avatars, 40 real clips)** from **31 identity-matched speakers** across **41 public YouTube videos**.

### Final Benchmark Highlights (`results/v4_roi_results/`)
- **Legacy baselines (2023–2024):** Highest ROC-AUC is **0.5779** (`VideoMAE Base`; 41/43 avatars missed at `0.50`).
- **D3 (avatar direction, `+volatility`):** Highest individual ROC-AUC (**0.6541**, 95% speaker CI `[0.530, 0.767]`); avatars showed higher mean volatility for **24 of 31 speakers** (`0.709` vs. `0.531`). At fixed `0.50`, it detects only `6/43` avatars (`F1 = 0.240`).
- **Spatio-Temporal Fusion (5-fold unseen-speaker CV):**
  - **2-feature RF (`D3 volatility + Effort FF++`):** Highest accuracy at `0.50` (**66.3%**, `55/83`, `26/43` avatars detected, `11/40` false alarms, `F1 = 0.650`, `ROC-AUC = 0.6119`).
  - **7-feature LR / RF (`6 D3 features + Effort FF++`):** `ROC-AUC = 0.6483` (LR, `F1 = 0.651`) and `0.6424` (RF, `F1 = 0.629`). Speaker-clustered bootstrap vs. D3 (`-0.012`, 95% CI `[-0.096, 0.077]`) shows no statistically demonstrated AUC advantage over D3 alone — the main gain is calibrated classification at `0.50`.
- **Interactive Demo (`app/demo.py`):** 2-tab Gradio app featuring a 31-speaker (62-clip) 1:1 face-cropped Twin Challenge (`Speaker 1–31` selectors + `Fusion · 2D RF` / `7D RF`) and a 5-stage live streaming Forensic Pipeline running locally on CPU or on Colab T4.

## Wiki Navigation
- [[Software Requirements Specification|Software-Requirements-Specification]] — Functional (FR-1..FR-7) and Non-Functional (NFR-1..NFR-5) requirements
- [[System Design & Architecture|System-Design-and-Architecture]] — Architecture, detector class hierarchy, multi-stream preprocessing, and evaluation protocol
- [[User Scenarios|User-Scenarios]] — End-to-end workflows from manifest ingestion to the interactive poster demo
- [[UI Mockups|UI-Mockups]] — Wireframes and state flows for the 2-tab Gradio demo
- [[Experiment Log|Experiment-Log]] — Phase-1 pilot history and final verified 83-clip `v4` benchmark tables
- [[Contributing & Workflow|Contributing-and-Workflow]] — Branching, CI/CD (`ruff` + `pytest`), and data hygiene policy

## Compute & Reproducibility
- **Code, Metadata & Results:** [gokhancenk/swe599](https://github.com/gokhancenk/swe599) (`ruff check src tests app` + 39 CPU `pytest` tests via GitHub Actions)
- **Video Sources:** `data/video_sources.csv` (41 YouTube videos, 31 channels) and `data/manifest.csv` + `data/manifest.folds.csv`
- **GPU Execution:** [Open Colab T4 Runner](https://colab.research.google.com/github/gokhancenk/swe599/blob/main/notebooks/colab_runner.ipynb)
- **Heavy Media Storage:** Google Drive (`MyDrive/swe599_data/`)
