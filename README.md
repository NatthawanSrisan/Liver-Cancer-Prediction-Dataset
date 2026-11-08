# Early-Detection-Rare-Cancer
This project is dedicated to my friend who passed away from late-stage gallbladder cancer. The goal is to build early screening AI for related cancers such as liver cancer, which can be an early indicator of spread in gallbladder cases.

# Early-Detection-Rare-Cancer

This project is dedicated to my friend who passed away from late-stage gallbladder cancer. The goal is to explore how Artificial Intelligence (AI) and Machine Learning (ML) can support earlier cancer risk assessment and potentially improve early detection.

## Project Overview

Gallbladder cancer is a rare but aggressive cancer that is often diagnosed at an advanced stage. This project explores machine learning approaches to identify patterns in patient-related clinical and demographic data that may be associated with gallbladder cancer outcomes.

The initial focus is on gallbladder cancer risk prediction, with an interest in exploring related hepatobiliary cancers, including liver cancer, in future research.

## Objectives

- Explore clinical and demographic factors associated with gallbladder cancer.
- Apply machine learning techniques to cancer-related data.
- Compare different classification algorithms.
- Evaluate model performance, particularly recall, to understand the ability to identify positive cases.
- Explore opportunities to improve prediction through feature engineering and model optimization.

## Dataset

The project uses a Kaggle gallbladder cancer dataset containing:

- **1,000 patient records**
- **21 features**
- Demographic variables: Age, Gender, BMI, and Ethnicity.
- Clinical variables: Smoking History, Diabetes, Gallstones, Abdominal Pain, and Jaundice.
- Additional variables: Tumor Size, Cancer Stage, CEA Level, CA 19-9 Level, and treatment-related information.

## Technologies & Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Dataset inspection and statistical analysis.
- Missing-value assessment.
- Distribution analysis and data visualization.

### 2. Data Preprocessing
- Categorical feature encoding using LabelEncoder.
- Separation of features and target variable.
- Train-test split (80:20).

### 3. Machine Learning Models

Three supervised learning algorithms were implemented and compared:

| Model | Purpose |
|---|---|
| Logistic Regression | Baseline classification |
| Random Forest | Ensemble-based classification |
| XGBoost | Gradient boosting classification |

### 4. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve

## Initial Results

The initial experiments showed:

- Random Forest achieved the highest accuracy of approximately **55.5%**.
- Logistic Regression achieved the highest recall of approximately **86%**.
- All three models showed moderate overall performance, indicating opportunities for further optimization.

These results highlight the importance of evaluating recall alongside accuracy in cancer-related prediction tasks.

## Limitations & Future Improvements

This project is an exploratory machine learning study, not a clinically validated cancer screening system.

Future development will focus on:

- Feature engineering and feature selection.
- Addressing class imbalance using SMOTE.
- Feature scaling and hyperparameter tuning.
- Excluding patient identifiers and post-diagnosis information when developing an early-risk prediction model.
- Exploring additional datasets for cross-dataset evaluation.
- Investigating related hepatobiliary cancers.

## Project Motivation

Beyond the technical work, this project represents a personal motivation to explore how technology can contribute to healthcare.

I hope that continued research in AI and Machine Learning can help support earlier risk identification, better clinical decision support, and ultimately contribute to improving patient outcomes.

---

**Author:** Natthawan Srisan

**Field:** Machine Learning | Artificial Intelligence | Healthcare AI
