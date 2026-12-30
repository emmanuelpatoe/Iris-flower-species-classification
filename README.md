# 🌸 Iris Flower Species Classification

## Project Overview

This project focuses on developing a supervised machine learning classification model that predicts the species of an iris flower based on four physical measurements: sepal length, sepal width, petal length, and petal width.

The objective was to explore and compare different classification algorithms, evaluate their performance using appropriate metrics, and optimise the best-performing model to improve its predictive capability.

The final model was built using Support Vector Machine (SVM) and achieved an accuracy of **96.67%** on the test dataset.

## Dataset Description

The dataset contains 150 observations across three iris flower species:

- Setosa
- Versicolor
- Virginica

**Features:**
- `sepal.length`
- `sepal.width`
- `petal.length`
- `petal.width`

**Target Variable:**
- `variety`

Each species contains 50 observations, making the dataset balanced.

## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Inspected the dataset structure, statistical summaries, and data quality.
- Checked for missing values and duplicate records.
- Examined the distribution of the three flower species.
- Created a pair plot to visualise relationships between features and identify patterns across species.

**Key Insight:** Petal length and petal width showed stronger discriminatory patterns between species, while some overlap was observed between Versicolor and Virginica.

### 2. Data Preprocessing
- Separated independent variables (X) from the target variable (y).
- Performed an 80:20 train-test split.
- Applied stratified sampling to maintain class proportions.
- Used StandardScaler for feature scaling.

The resulting datasets contained:
- Training: 120 observations.
- Testing: 30 observations.

Feature scaling was applied to KNN and SVM, while Decision Tree used the original features.

### 3. Model Development

Three classification algorithms were implemented and compared:

- **K-Nearest Neighbours (KNN):** Classifies observations based on their nearest neighbours.
- **Decision Tree:** Uses feature-based decision rules to classify observations.
- **Support Vector Machine (SVM):** Identifies decision boundaries that separate different classes.

### 4. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Macro averaging was used for precision, recall, and F1-score to give equal importance to all three species.

**Model Comparison Results:**

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| KNN | 93.33% | 94.44% | 93.33% | 93.27% |
| Decision Tree | 93.33% | 93.33% | 93.33% | 93.33% |
| SVM | **96.67%** | **96.97%** | **96.67%** | **96.66%** |

SVM demonstrated the strongest overall performance on the test dataset.

### 5. Cross-Validation

Five-fold stratified cross-validation was performed to assess model consistency and generalisation.

| Model | Mean Accuracy | Standard Deviation |
|---|---:|---:|
| KNN | 95.83% | 2.64% |
| Decision Tree | 95.00% | 1.67% |
| SVM | **96.67%** | **1.67%** |

SVM achieved the highest mean cross-validation accuracy, supporting its selection for further optimisation.

### 6. Hyperparameter Tuning

GridSearchCV was used to optimise the SVM classifier.

The following hyperparameters were investigated:

- C
- Gamma
- Kernel

**Best Parameters Identified:**

```python
{
    'svc__C': 1,
    'svc__gamma': 0.1,
    'svc__kernel': 'rbf'
}
```

**Best Cross-Validation F1-score:** 97.49%

The tuned model achieved:

- Test Accuracy: 96.67%
- Macro Precision: 96.97%
- Macro Recall: 96.67%
- Macro F1-score: 96.66%

The tuned model maintained the original SVM's test accuracy while achieving a strong cross-validation F1-score.

### 7. Model Saving and Prediction

The optimised SVM model was saved using Joblib.

A reusable prediction function was developed to accept the four flower measurements and return:

- Predicted flower species.
- Estimated prediction confidence.

**Sample Prediction Results:**

| Predicted Species | Confidence |
|---|---:|
| Setosa | 97.70% |
| Versicolor | 91.21% |

The saved model and prediction function make it possible to classify new iris flower measurements without retraining the model.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Key Learnings

Through this project, I strengthened my understanding of:

- Exploratory Data Analysis and data visualisation.
- Feature scaling and stratified train-test splitting.
- Supervised machine learning classification.
- Comparing classification algorithms using multiple evaluation metrics.
- Confusion matrix interpretation.
- Stratified five-fold cross-validation.
- Hyperparameter optimisation using GridSearchCV.
- Saving trained machine learning models.
- Building reusable prediction functions with confidence estimates.

## Conclusion

This project provided practical experience in developing and evaluating supervised machine learning classification models.

After comparing three algorithms, Support Vector Machine emerged as the strongest performer, achieving **96.67% test accuracy** and **97.49% cross-validation F1-score** after hyperparameter optimisation.

Beyond achieving strong predictive performance, the project reinforced the importance of proper preprocessing, model evaluation, cross-validation, and hyperparameter tuning when building reliable machine learning solutions.

---

**Project Status:** Completed ✅

**Author:** Emmanuel Adeyemi

**Field:** Data Science | Machine Learning | Supervised Learning
