# Baseline Model

`baseline_model.ipynb`

## Baseline Model Results

### Model Selection
- **Baseline Model Type:** Logistic Regression
- **Rationale:** Logistic Regression is a simple, fast, and interpretable classifier that works well as a baseline for binary problems. It requires little hyperparameter tuning and gives coefficients that help assess feature importance.

### Model Performance
- **Evaluation Metric:** Accuracy, Precision, Recall, F1-score (primary); MSE and R² reported on predicted probabilities for completeness.
- **Performance Score:**
  - Accuracy: 0.9677
  - Precision: 0.9412
  - Recall: 1.0000
  - F1-score: 0.9697
  - MSE (proba): 0.0397
  - R2 (proba): 0.8410
- **Cross-Validation Score:** CV Accuracy Mean: 0.9006, CV Accuracy Std: 0.0636

### Evaluation Methodology
- **Data Split:** 70/15/15 train/validation/test using stratified splits. The validation set is used for tuning; the test set is held for final evaluation.
- **Evaluation Metrics:**
  - **Accuracy:** overall correctness; easy to interpret when classes are balanced.
  - **Precision / Recall / F1-score:** give insight into false positive vs false negative trade-offs; F1 is useful when class balance is uncertain.
  - **MSE / R² (on probabilities):** inform how well predicted probabilities match true labels (useful for probability calibration).
- **Cross-Validation:** Stratified 5-fold CV is used to estimate generalization and measure variance across folds.

### Metric Practical Relevance
- **Accuracy:** Quick sanity-check of overall model performance.
- **Precision:** Important when false positives are costly (e.g., misclassifying a 'sad' song as 'happy').
- **Recall:** Important when missing positive cases is costly (e.g., failing to detect 'happy' songs for a mood playlist).
- **F1-score:** Balances precision and recall for a single summary metric when costs are symmetric.
- **MSE / R² (probabilities):** Useful if downstream decisions use predicted probabilities rather than hard labels.

## Next Steps
This baseline model serves as a reference point for evaluating more sophisticated models in the [Model Definition and Evaluation](../3_Model/README.md) phase.
