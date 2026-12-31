# Weather Predictor Classifier KNIME Model

**Author:** William Wu  
**Project Type:** Individual University Project (Introduction to Data Analytics)  
**Completed:** 2024  
**Tools:** KNIME Analytics Platform, Kaggle  

## Overview

This project builds and evaluates six machine learning classifiers in KNIME to predict the `RainTomorrow` target variable (0 for No, 1 for Yes) using an Australian weather dataset. After preprocessing, feature filtering, and 10-fold cross-validation, the best-performing model was used to generate predictions on an unseen dataset and evaluated on Kaggle.

The full sanitised report, including preprocessing rationale, confusion matrices, ROC curves, and KNIME workflow screenshots, is included as a PDF in this repository.

## Data Preprocessing

1. **Missing Value Handling:** Replaced `NA` values with consistent missing-value markers and split attributes into categorical and numerical groups.
   - **Categorical columns** (`Location`, `WindGustDir`, `WindDir9am`, `WindDir3pm`, `RainToday`, `RainTomorrow`): imputed with the most frequent value (mode).
   - **Normally distributed numeric columns** (`MinTemp`, `MaxTemp`, `Humidity9am`, `Humidity3pm`, `Pressure9am`, `Pressure3pm`, `Temp9am`, `Temp3pm`): imputed with the mean.
   - **Skewed numeric columns** (`Rainfall`, `Evaporation`, `Sunshine`, `WindGustSpeed`, `WindSpeed9am`, `WindSpeed3pm`, `Cloud9am`, `Cloud3pm`): imputed with the median.
2. **Feature Selection:** Used a Linear Correlation Matrix to identify features negatively correlated with `RainTomorrow` (`WindGustDir`, `MaxTemp`, `Pressure9am`, `Pressure3pm`, `Temp3pm`, `Sunshine`) and filtered them out to reduce noise and overfitting.
3. **Target Formatting:** Converted `RainTomorrow` into readable labels (`No` / `Yes`) during training, then mapped predictions back to `0` / `1` for Kaggle submission.

## Evaluation Workflow

Each classifier was tested across three stages in KNIME:
1. Regular partitioning with default node settings to validate inputs and data types.
2. Regular partitioning with parameter optimisation loops to tune learner settings.
3. 10-fold cross-validation (`X-Partitioner`) using the optimised parameters to produce reliable final accuracy and AUC scores.

## Model Comparison Results

| Model | Training Accuracy | Error Rate | AUC | Kaggle Score | Key Parameters |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Decision Tree | 83.384% | 16.616% | 0.788 | 0.70417 | Gini Index, MDL Pruning, 12 records/node |
| K-Nearest Neighbour | 84.01% | 15.99% | 0.833 | 0.69935 | Distance-weighted, k = 27 |
| Random Forest | 84.808% | 15.192% | 0.801 | 0.71146 | Ensemble tree learner |
| Support Vector Machine | 83.976% | 16.024% | 1.000 | 0.69283 | Power 1.0, Bias 0.0, Gamma 0.1 |
| Neural Network (MLP) | 83.867% | 16.133% | 0.801 (ROC: 0.844) | 0.71162 | 200 max iterations, 2 hidden layers, 25 neurons |
| **Gradient Boosted Trees** | **85.771%** | **14.229%** | **0.801 (ROC: 0.716)** | **0.75435** | **10 levels, 297 models, 0.1 learning rate** |

## Best Model and Kaggle Score

**Gradient Boosted Trees** achieved the strongest overall performance, reaching **85.771%** training accuracy and a public Kaggle score of **0.75435**. Because it trains trees sequentially on residual errors, it captured non-linear weather relationships effectively while maintaining strong generalisation on unseen data, though with higher computational cost during 10-fold cross-validation.

## My Contributions

- Built the end-to-end KNIME preprocessing pipeline, including custom mean, median, and mode imputation strategies.
- Analysed feature correlations and filtered negatively correlated attributes.
- Trained, tuned, and cross-validated six classification algorithms using KNIME parameter optimisation loops.
- Exported final predictions from the winning Gradient Boosted Trees model and evaluated them on Kaggle.
- Documented findings, confusion matrices, ROC curves, and workflow
