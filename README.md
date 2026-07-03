# 🧬 BioDINO: Biology-Aware Self-Supervised Learning for Histopathology Image Representation

![Python](https://img.shields.io/badge/Python-3.10-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![SSL](https://img.shields.io/badge/Self--Supervised-Learning-success)
![Medical Imaging](https://img.shields.io/badge/Domain-Histopathology-green)

## 📖 Overview

BioDINO is a biology-aware extension of the DINO self-supervised learning framework designed for histopathology image analysis.

Instead of learning only from image augmentations, BioDINO incorporates biological prior information derived from pathology-specific attention maps. These biological priors guide the model towards nuclei-rich and diagnostically relevant tissue regions, producing more meaningful feature representations.

The project demonstrates how biological knowledge can be integrated into self-supervised representation learning without requiring manual annotations.

---

## ✨ Key Features

- Self-Supervised Learning using DINO
- Biology-aware attention guidance
- Attention fusion with pathology priors
- Knowledge distillation
- Feature visualization using t-SNE
- Few-shot evaluation
- Interpretability through attention maps

---

# Project Pipeline

Dataset

Baseline DINO Feature Extraction

Attention Map Generation

Biological Prior Extraction

Bio-aware Attention Fusion

Knowledge Distillation

BioDINO Training

Evaluation & Visualization


## Methodology

### Phase 1
Dataset preparation and visualization

### Phase 2
Baseline DINO feature extraction

### Phase 3
Attention map generation

### Phase 4
Biological prior generation

### Phase 5
Bio-aware attention fusion

### Phase 6
Attention-guided knowledge distillation

### Phase 7
BioDINO representation learning

### Phase 8
Evaluation using:
- t-SNE
- K-Means Clustering
- Logistic Regression
- ROC Curve
- Confusion Matrix
- F1 Score

---


## Results
| Metric               | DINO      | BioDINO                | Interpretation                  |
| -------------------- | --------- | ---------------------- | ------------------------------- |
| Silhouette Score     | 0.3399    | **0.3629**             | Better cluster separation       |
| Davies-Bouldin Index | **1.266** | 1.426                  | Slightly less compact clusters  |
| Stability            | 0.070339  | 0.070449               | Nearly identical robustness     |
| t-SNE                | Baseline  | Better visual grouping | Improved embedding organization |

BioDINO demonstrates improved representation quality by aligning learned attention with biologically meaningful regions.

---

## Visual Results

### Pipeline

![Pipeline](pipeline.png)

---

### t-SNE Embeddings

![tSNE](tsne.png)

## Technologies

- Python
- PyTorch
- NumPy
- OpenCV
- Matplotlib
- Scikit-Learn
- Google Colab

---

## Future Work

- Vision Transformer fine-tuning
- Multi-organ pathology datasets
- Weakly supervised segmentation
- Multi-scale biological attention
- Foundation model adaptation
- Clinical deployment



**Latika Adhikari**

Machine Learning Intern

DRDO Internship Project
