# SWE 599 — Detection of Commercial AI Avatars

> **Boğaziçi University — M.S. in Software Engineering (Fall 2026)**  
> **Student:** Gökhan Cenk Aydın (`2024719132`) · **Advisor:** Prof. Berk Gökberk

Welcome to the engineering Wiki for **SWE 599: Detection of Commercial AI Avatars**. This Wiki mirrors the SWE 573 software engineering documentation and live experimental progress of the repository.

## Project Overview
Modern commercial AI avatar platforms (HeyGen Avatar V, Synthesia, VEED AI, Creatify Aurora 2, Seedance 2.5, Higgsfield, etc.) generate photorealistic talking-head videos without classical face-swap blending seams. Our Phase-1 pilot study (20 identity-matched clips) showed that 2023–2024 face-swap detectors fail severely on commercial AI avatars (ROC-AUC 0.34–0.58).

In Phase 2, we scale the identity-matched benchmark to **~100 clips (50 AI avatars + 50 authentic twins)** and implement/evaluate **2025 SOTA AI-video forensic methods** (**D3** ICCV'25, **ReStraV** NeurIPS'25, **Effort** ICML'25, **DeMamba**) alongside our **Avatar Forensics Fusion** detector (evaluated via speaker-disjoint 5-fold CV), robustness tests, and a live **Gradio Demo**.

## Wiki Navigation
- [[Software Requirements Specification|Software-Requirements-Specification]] — Functional (FR-1..FR-7) and Non-Functional (NFR-1..NFR-5) requirements
- [[System Design & Architecture|System-Design-and-Architecture]] — Component, class, and sequence diagrams + Colab/Drive/GitHub architecture
- [[User Scenarios|User-Scenarios]] — End-to-end use cases from dataset ingestion to live poster demo
- [[UI Mockups|UI-Mockups]] — Wireframes and state flows for the Gradio interactive demo
- [[Experiment Log|Experiment-Log]] — Phase-1 pilot metrics and Phase-2 experiment tracking
- [[Contributing & Workflow|Contributing-and-Workflow]] — Branching, PR size limits, CI/CD, and data hygiene rules

## Compute & Reproducibility
- **Code & CI/CD:** [gokhancenk/swe599](https://github.com/gokhancenk/swe599) (`ruff` + `pytest` via GitHub Actions)
- **GPU Execution:** [Open Colab T4 Runner](https://colab.research.google.com/github/gokhancenk/swe599/blob/main/notebooks/colab_runner.ipynb)
- **Heavy Media Storage:** Google Drive (`MyDrive/swe599_data/`)
