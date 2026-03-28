# IDRiD-CNN-Hybrid: Replication and Analysis of a Lightweight CNN for Diabetic Retinopathy Classification

---

## 📄 Paper Replicated
**“A lightweight CNN for Diabetic Retinopathy classification from fundus images”**  
Gayathri S., Varun P. Gopi, P. Palanisamy  
*Biomedical Signal Processing and Control, 2020*  
DOI: https://doi.org/10.1016/j.bspc.2020.102115  

---

## 🧠 Overview

This project is a **reproduction and critical evaluation** of the method proposed in the original paper, which combines:

- A **lightweight CNN** for feature extraction (32-dimensional feature vector)
- Classical machine learning classifiers (especially **J48 decision tree**) for classification

The original paper reports **extremely high performance (~99.8% accuracy)** on multiple datasets, including IDRiD.

---

## 🎯 What This Replication Does Differently

This is **not a direct reimplementation** — it is a **controlled replication with realistic constraints**, aimed at testing reproducibility.

### Key differences from the original work:

- Used **2-fold stratified cross-validation** (instead of 10-fold)
- **No heavy preprocessing** (e.g., no CLAHE, no green-channel extraction)
- **No data augmentation**
- CNN trained **from scratch (no pretraining)**
- Replaced/approximated **J48 with a scikit-learn decision tree (entropy-based)**
- Evaluated **multiple classifiers**, not just J48:
  - SVM  
  - Random Forest  
  - MLP  
  - Decision Tree (J48-like)  
  - XGBoost  

---

## 📊 Results (IDRiD – Binary Classification)

| Classifier       | Accuracy (%) |
|----------------|-------------|
| **MLP (best)** | **74.01**   |
| XGBoost        | 72.25       |
| Random Forest  | 72.25       |
| SVM            | 71.81       |
| Decision Tree  | 66.08       |

### 📌 Best Model: MLP

- DR detection performs well
- Normal class detection is weaker (class imbalance effect)

### Classification Report:

| Class       | Precision | Recall | F1-score |
|------------|----------|--------|----------|
| Normal (0) | 0.55     | 0.45   | 0.50     |
| DR (1)     | 0.80     | 0.85   | 0.82     |

---

## ⚠️ Key Finding: Huge Reproducibility Gap

| Study                | Accuracy |
|---------------------|----------|
| Original Paper (J48)| ~99.76%  |
| This Replication    | 74.01%   |

This **~25% drop** suggests the original results are **not easily reproducible under standard conditions**.

---

## 🔍 Why the Gap Exists

### 1. Evaluation Strategy
- 10-fold CV (paper) vs **2-fold CV (ours)**
- Fewer folds → higher variance and lower stability

### 2. Missing Preprocessing
Original paper likely benefits from:
- Contrast enhancement (CLAHE)
- Green channel extraction
- Image normalization

### 3. Training Differences
- Exact hyperparameters are not fully specified:
  - learning rate  
  - regularization  
  - initialization  
  - stopping criteria  

### 4. Possible Data Leakage
The very high reported accuracy (~99.8%) raises concerns about:
- improper cross-validation splits
- overlap between training and test data

### 5. CNN Training Strategy
- We trained from scratch
- Original work may rely on:
  - better initialization
  - implicit tuning
  - undocumented techniques

---

## 🧪 Contribution of This Replication

This project shows that:

- The proposed CNN **does not generalize well without careful tuning**
- Classical ML classifiers **do not achieve near-perfect accuracy by default**
- Reported results may depend heavily on:
  - preprocessing
  - dataset-specific conditions
  - or experimental setup

> The method is **not plug-and-play as implied** in the original paper.

---

## 📁 Project Structure
idrid-cnn-hybrid/
├── notebooks/
│ ├── cnn_2fold_cv.ipynb
│ └── classifier_comparison.ipynb
├── models/
│ └── cnn-6-best.pkl
├── data/
│ └── processed/
│ └── idrid_ready_VALID.csv
├── results/
│ └── plots/
├── README.md
├── requirements.txt
└── .gitignore


---

## 🚀 Future Work

To better match the original paper:

- Add full preprocessing pipeline (CLAHE, green channel)
- Use **10-fold cross-validation**
- Perform **hyperparameter tuning**
- Try **transfer learning**
- Investigate **data leakage explicitly**

---

## 💬 Final Takeaway

High reported performance in medical imaging papers should be interpreted carefully unless **fully reproducible pipelines** are available.
