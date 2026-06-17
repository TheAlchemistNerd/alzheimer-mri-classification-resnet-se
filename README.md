# Multi-Class Alzheimer's Disease Classification from MRI: A ResNet-SE Approach

[![Paper](https://img.shields.io/badge/Paper-PDF-red)](alzheimer-s-disease-prediction-using-deep-learning_final.pdf)
[![Code](https://img.shields.io/badge/Code-PyTorch-blue)](alzheimer-s-disease-prediction-using-deep-learning_final.ipynb)

This repository contains the official implementation of the study: **"Multi-Class Alzheimer's Disease Classification from MRI: A ResNet-SE Approach with Enhanced Interpretability"**.

## Overview
Alzheimer's Disease (AD) is a progressive neurodegenerative disorder. Early and accurate detection is critical for effective intervention. This project proposes a deep learning framework based on a **ResNet-18** architecture enhanced with **Squeeze-and-Excitation (SE) attention mechanisms** to classify MRI scans into four stages:
1.  **Non-Demented** (CDR 0)
2.  **Very-Mild Demented** (CDR 0.5)
3.  **Mild Demented** (CDR 1)
4.  **Moderate Demented** (CDR 2)

### Key Features
-   **Model:** ResNet-18 + Squeeze-and-Excitation (SE) Blocks.
-   **Transfer Learning:** Pre-trained on ImageNet.
-   **Imbalance Handling:** Focal Loss, Class-Balanced Sampling, and Targeted Data Augmentation.
-   **Interpretability:** Grad-CAM visualizations to map model decisions to neuroanatomical biomarkers (e.g., hippocampal atrophy).

## Dataset
The model was trained and evaluated on a dataset of 6,400 T1-weighted structural MRI slices.
-   **Source:** [Mendeley Data (DOI:10.17632/xx9zzz6t54.1)](https://data.mendeley.com/datasets/xx9zzz6t54/1)
-   **Total Images:** 6,400 (5,121 Train / 1,279 Test)
-   **Class Distribution:** Severely imbalanced, with only ~1% of samples in the Moderate Demented stage.

## Results
The model achieves state-of-the-art performance for four-class Alzheimer's progression modeling:
-   **Accuracy:** 78.89%
-   **Macro F1-Score:** 82.56%
-   **Weighted F1-Score:** 79.08%
-   **Moderate Demented Recall:** 100%
-   **Very-Mild Sensitivity:** 71.21%

## Project Structure
```text
├── Alzheimer_Dataset/          # Dataset directory (train/test splits)
├── alzheimer-s-disease-prediction-using-deep-learning_final.ipynb # Main training notebook
├── research_paper.tex          # LaTeX source for the manuscript
├── research.Rmd                # R Markdown for theoretical framework
├── references.bib              # Bibliography file
├── figures/                    # Grad-CAM and training curve plots
└── README.md                   # This file
```

## Setup & Installation

### Prerequisites
- Python 3.8+
- PyTorch 2.0+
- CUDA-enabled GPU (recommended)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/alzheimer-classification-resnet-se.git
   cd alzheimer-classification-resnet-se
   ```

2. Install dependencies:
   ```bash
   pip install torch torchvision pandas scikit-learn matplotlib seaborn opencv-python
   ```

3. Prepare the dataset:
   Download the [Alzheimer's Dataset](https://data.mendeley.com/datasets/xx9zzz6t54/1) and place it in the `Alzheimer_Dataset/` folder.

## Usage
Open the Jupyter notebook `alzheimer-s-disease-prediction-using-deep-learning_final.ipynb` to run the training and evaluation pipeline.


```
## Citation
If you use this work in your research, please cite:
```bibtex
@misc{maritim2025resnetse,
  author = {Maritim, Lorna and Tonui, Ismael K.},
  title = {Multi-Class Alzheimer's Disease Classification from MRI: A ResNet-SE Approach with Enhanced Interpretability},
  year = {2025}
}
```

---
*Developed by Lorna Maritim & Ismael K. Tonui.*
