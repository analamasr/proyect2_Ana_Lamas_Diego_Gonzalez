# Pose-Based Recognition for Cross-Signer Generalization in Isolated Sign Language Recognition

Computer Vision II — Final Project (Part 2)
Interuniversity Master's Degree in Artificial Intelligence 2025/2026 · Universidade de Vigo

**Authors:** Ana Lamas Rodríguez and Diego González González

---

## Overview

This repository contains the **two notebooks of a single project** on isolated sign language
recognition (ISLR) on the **AUTSL** dataset. The research question is whether a normalized
**pose-based Transformer** generalizes to **unseen signers** better than an **RGB-based baseline**,
evaluated under the official AUTSL **signer-independent split** (disjoint signers in train / val / test).

The two notebooks are complementary stages of the same study and are meant to be read **in order**:

1. **Notebook 1 — RGB baseline.** An R3D-18 (3D ResNet) pretrained on Kinetics-400, fine-tuned on
   AUTSL. Establishes the appearance-based reference point.
2. **Notebook 2 — Pose model.** A SPOTER-style pose Transformer over MediaPipe Holistic keypoints.
   This is the main model, and it is compared against the baseline from Notebook 1.

Both notebooks use the **same dataset, the same 226 classes, and the same signer-independent split**,
so the comparison is fair. The headline result is that the pose model degrades far less when moving
to unseen signers (train→test macro-F1 gap of **0.08** vs **0.37** for the RGB baseline), supporting
the hypothesis that a pose representation discards signer-specific appearance.

---

## Repository contents

| File | Description |
|------|-------------|
| `notebook1_rgb_baseline.ipynb` | Stage 1 — RGB baseline (R3D-18). |
| `notebook2_pose_spoter.ipynb`  | Stage 2 — pose Transformer (SPOTER). Main model + comparison + extension. |
| `README.md` | This file. |

> The notebooks are committed **with their outputs**, so you can open them directly to
> inspect the metrics, tables, and figures without running anything or open the html version.

---

## How to run (recommended: Kaggle with GPU)

These notebooks were developed and run on **Kaggle with a GPU enabled**. We recommend running them
there, since they rely on Kaggle-hosted datasets and a GPU runtime. The exact versions used for the
submission are public on Kaggle:

- **Notebook 1 (RGB baseline):** https://www.kaggle.com/code/modiegoti/n1-project2
- **Notebook 2 (Pose model):** https://www.kaggle.com/code/analamas/v3-ana-proyect2

### Option A — open the Kaggle links directly
Just open the links above. They already contain the saved outputs and run end-to-end on Kaggle.

### Option B — upload the notebooks from this repo to Kaggle
1. Download `notebook1_rgb_baseline.ipynb` and/or `notebook2_pose_spoter.ipynb` from this repo.
2. On Kaggle: **Create → New Notebook → File → Import Notebook**, and upload the `.ipynb`.
3. In **Settings**, enable **Accelerator → GPU** and **Internet → ON** (Notebook 1 downloads the
   pretrained R3D-18 weights from PyTorch Hub).
4. Add the required dataset as input (see below) and run all cells.

### Datasets (added as Kaggle inputs)
- **Notebook 1 (RGB):** `ngphmng/autsl-dataset` — AUTSL RGB videos (`*_color.mp4`) + train/val/test CSVs.
- **Notebook 2 (Pose):** `trnvngquct/austl-processed-dataset-mediapipe-landmarks` — AUTSL with
  MediaPipe Holistic landmarks (per-sample parquet) + CSVs.

> Running locally is possible but not recommended: Notebook 1 decodes thousands of videos (GPU and a
> video-capable environment needed), and both expect the Kaggle dataset folder structure.

---

## Results summary

| Model | Train acc. | Test acc. | Test macro-F1 | Train→test F1 gap |
|-------|-----------:|----------:|--------------:|------------------:|
| RGB baseline (R3D-18) | 0.7198 | 0.3645 | 0.3334 | 0.374 |
| Pose Transformer (SPOTER) | 0.9997 | 0.9214 | 0.9192 | 0.080 |

Extension (pose augmentation, Notebook 2): a negative result — augmentation slightly lowered the
pose model (test macro-F1 0.9192 -> 0.9158), reported as informative.

The RGB baseline was trained under a reduced compute budget (8 frames/clip, 12 epochs) due to the
shared Kaggle environment; its absolute score is treated as a lower bound, and the comparison rests
on the cross-signer **gap** rather than the absolute value.

---

## Notes

- Suggested reading order: **Notebook 1 -> Notebook 2**.
- The full technical report (5–6 pages) accompanying these notebooks is submitted separately via the
  course form.
- An AI assistant was used to support code, debugging, and writing; all output was reviewed and
  verified by the authors, who take full responsibility for the final work.
