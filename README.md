# Breast Cancer Classification – ROC-AUC & SMOTE Evaluation

## Overview
This project applies multiple classification models to predict breast cancer
diagnosis using the Breast Cancer Wisconsin (Diagnostic) dataset. The primary
focus is on **robust model evaluation**, emphasizing **ROC-AUC** and the impact
of **SMOTE** on an imbalanced medical dataset rather than relying solely on
accuracy.

## Key Skills Demonstrated
- Binary classification for medical diagnosis
- Model comparison (LR, KNN, Decision Tree, SVM, Neural Network)
- Evaluation using ROC-AUC, accuracy, and confusion matrices
- Handling class imbalance with SMOTE
- Interpreting trade-offs relevant to clinical decision-making

## Dataset
Breast Cancer Wisconsin (Diagnostic) dataset.

- Target variable: diagnosis (malignant vs benign)
- Features: computed from digitized images of fine needle aspirate (FNA)
- The dataset is moderately imbalanced, making ROC-AUC a more reliable metric
  than accuracy alone.

> Note: Dataset files are not included by default. A small sample can be added
to `data_sample/`, or the dataset can be obtained from public UCI repositories.

## Methodology
1. Removed non-informative ID columns
2. Scaled numerical features where required
3. Trained baseline models **without SMOTE**
4. Trained equivalent models **with SMOTE** using pipeline-based workflows
5. Compared model performance using:
   - Accuracy
   - ROC-AUC
6. Selected the best-performing models based on ROC-AUC and stability

## Results

### Model Performance Summary

| Model | Accuracy (No SMOTE) | ROC-AUC (No SMOTE) | Accuracy (SMOTE) | ROC-AUC (SMOTE) |
|------|--------------------|--------------------|-----------------|----------------|
| Logistic Regression | 0.9737 | 0.9864 | 0.9737 | 0.9864 |
| KNN | 0.9474 | 0.9835 | 0.9561 | 0.9826 |
| Decision Tree | 0.9035 | 0.9377 | 0.9123 | 0.9287 |
| SVM | 0.9737 | 0.9927 | 0.9825 | **0.9947** |
| Neural Network | **0.9825** | **0.9947** | **0.9825** | 0.9937 |

### Best Model
- **Best ROC-AUC (overall):** SVM with SMOTE (ROC-AUC = **0.9947**)
- **Best Accuracy:** Neural Network (Accuracy = **0.9825**)
- **Most balanced performer:** Neural Network and SVM

## Discussion
Across all models, ROC-AUC proved to be a more informative metric than accuracy,
given the imbalanced nature of the dataset. Linear and kernel-based models
(Logistic Regression and SVM) performed particularly well, achieving high
discriminative power even without SMOTE.

Applying SMOTE improved performance for some models, notably KNN and SVM,
by increasing minority-class sensitivity. However, gains were not universal,
highlighting that oversampling should be applied selectively rather than by
default.

Neural Networks achieved the highest accuracy and competitive ROC-AUC values,
demonstrating strong overall performance, while SVM with SMOTE achieved the
single highest ROC-AUC score, making it especially suitable when minimizing
false negatives is critical.

## Conclusion
This project demonstrates that **model evaluation strategy is as important as
model selection**, particularly in medical applications. ROC-AUC provided a
more reliable assessment than accuracy alone, and SMOTE proved beneficial for
certain models but not universally required.

Based on the results, **SVM with SMOTE** is the preferred model when prioritizing
diagnostic sensitivity, while the **Neural Network** offers a strong balance of
accuracy and discrimination.

## Next Steps
- Tune classification thresholds to reduce false negatives
- Add confidence intervals for ROC-AUC
- Apply model explainability techniques (e.g., SHAP) for clinical transparency
