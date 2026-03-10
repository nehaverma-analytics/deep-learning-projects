# MBA Admission Prediction using Neural Networks

## Project Overview

This project predicts whether a candidate will receive admission into an MBA program based on academic and profile-related attributes. A neural network classification model is used to learn patterns in applicant data and predict admission outcomes.

The project demonstrates the use of deep learning techniques for structured tabular data and evaluates the model using multiple classification metrics.

---

## Objective

The goal of this project is to build a predictive model that can determine whether a candidate is likely to be admitted into an MBA program based on their profile attributes.

This type of predictive modeling can support admission decision analysis and candidate evaluation systems.

---

## Dataset Description

The dataset includes candidate attributes such as:

- Academic performance
- Standardized test scores
- Work experience
- Other profile-related features

Target Variable:

- **Admission Status (Yes / No)**

This is a **binary classification problem**.

---

## Exploratory Data Analysis (EDA)

The following analysis steps were performed:

- Data cleaning and preprocessing
- Handling missing values
- Distribution analysis of variables
- Feature correlation analysis
- Visualization of important predictors

Key insights from the analysis:

- Academic metrics strongly influence admission outcomes
- Certain profile attributes show meaningful correlations with admission decisions
- Some variables required normalization before model training

---

## Machine Learning Approach

### Neural Network Classifier

A feedforward neural network was used for classification.

Model characteristics:

- Fully connected neural network
- Hidden layers with nonlinear activation functions
- Sigmoid output layer for binary classification

Neural networks are effective in capturing nonlinear relationships between applicant features and admission outcomes.

---

## Model Performance

The trained model achieved the following performance metrics:

| Metric | Score |
|------|------|
| Accuracy | **92%** |
| Precision | **93%** |
| Recall | **93%** |

These results indicate strong performance in correctly identifying both admitted and non-admitted candidates.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TensorFlow / Keras
- Scikit-learn
- Jupyter Notebook

---

## Model Workflow

1. Data loading and preprocessing
2. Exploratory Data Analysis
3. Feature preparation and scaling
4. Neural network model development
5. Model training and validation
6. Performance evaluation

---

## Possible Improvements

- Hyperparameter tuning
- Comparison with classical ML models (Logistic Regression, Random Forest, XGBoost)
- Feature engineering
- Model interpretability using SHAP

---

## Author

**Neha Verma**  
Data Science | Machine Learning | Generative AI

LinkedIn: https://www.linkedin.com/in/nehavermadataanalytics






