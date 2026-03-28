# IDRiD-CNN-Hybrid: Diabetic Retinopathy Detection using CNN Features + Classical ML

**Replication Study** of a hybrid CNN + Decision Tree (J48) approach for binary Diabetic Retinopathy classification on the **IDRiD** dataset.

### Overview
- Extracted 32-dimensional deep features from a custom CNN
- Compared multiple classical classifiers on top of these features: SVM, Random Forest, MLP, J48-like Decision Tree, and XGBoost
- Performed 2-fold cross-validation

### Results (Our Replication)

**Best Model (MLP):** **74.01%** overall accuracy on fold 2

**Detailed Results (Fold 2):**

| Classifier     | Overall Acc (%) |
|----------------|-----------------|
| MLP            | 74.01           |
| XGBoost        | 72.25           |
| Random Forest  | 72.25           |
| SVM            | 71.81           |
| J48-like       | 66.08           |

**Best Model Classification Report (MLP):**

| Class | Precision | Recall | F1-Score | Support |
|-------|-----------|--------|----------|---------|
| Normal (0) | 0.55     | 0.45   | 0.50     | 64      |
| DR (1)     | 0.80     | 0.85   | 0.82     | 163     |

**Note:** The original research paper reported significantly higher accuracy (~93%). Our replication achieves lower performance. Possible reasons include differences in:
- CNN architecture and training hyperparameters
- Preprocessing (we used raw resized images)
- Data augmentation (none applied in this version)
- Exact feature extraction setup and classifier tuning

This repository contains a transparent replication attempt with full code and results.

### Project Structure
