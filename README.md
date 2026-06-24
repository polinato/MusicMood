# MusicMood

## Repository Link
https://github.com/polinato/MusicMood/

## Description
For our project, we aim to analyze happy and sad playlists from Spotify. Using the platform’s API, we will extract audio features and track-level analysis data, and train a machine learning model to classify and predict the emotional mood of songs based on these characteristics.

### Task Type

Classification

### Results Summary

#### Best Model Performance
- **Best Model:** Logistic Regression (baseline model)
- **Evaluation Metric:** Accuracy (primary); Precision/Recall/F1 also reported
- **Final Performance:** Test Accuracy = 0.9344 (93.44%); Cross-Validation Accuracy Mean = 0.9006 (std 0.0636)

#### Model Comparison
- **Baseline Performance:** Logistic Regression — Test Accuracy 93.44% (CV mean 90.06% ± 6.36%)
- **Improvement Over Baseline:** The Random Forest (binary happy/sad) model achieved 87.88% accuracy on the test set, i.e. about -5.56 percentage points compared to the baseline.
- **Best Alternative Model:** Random Forest (2-moods) — Test Accuracy 0.8788 (classification report and per-class F1-scores available in 3_Model/random_forest_2moods.ipynb)

#### Key Insights
- **Most Important Features:** `valence` (0.245), `acousticness` (0.134), `energy` (0.121), `danceability` (0.116), `speechiness` (0.099) — impurity-based importances from the Random Forest (see 3_Model/random_forest_2moods.ipynb)
- **Model Strengths:** Logistic Regression provides a strong, interpretable baseline with high test accuracy; Random Forest captures non-linear interactions and supplies feature importance rankings.
- **Model Limitations:** Relatively small / localized dataset and limited test set size; potential class imbalance and overfitting risk; audio features alone may miss lyrical or contextual mood cues; impurity-based feature importances can be biased for some feature types.
- **Business Impact:** Models can automate mood tagging and support playlist classification or recommendation; baseline logistic regression is sufficiently accurate for exploratory use, but for production-grade deployment we recommend validating on a larger, more diverse dataset and adding contextual features (lyrics, metadata).

## Documentation

1. **[Literature Review](0_LiteratureReview/README.md)**
2. **[Dataset Characteristics](1_DatasetCharacteristics/exploratory_data_analysis.ipynb)**
3. **[Baseline Model](2_BaselineModel/baseline_model.ipynb)**
4. **[Model Definition and Evaluation](3_Model/model_definition_evaluation)**
5. **[Presentation](4_Presentation/README.md)**

## Cover Image

![Project Cover Image](CoverImage/cover_image.png)
