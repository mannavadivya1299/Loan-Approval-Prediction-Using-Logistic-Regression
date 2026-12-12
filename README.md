# 🏦 Loan Approval Prediction Using Logistic Regression

## 📌 Project Overview

Loan Approval Prediction is a Machine Learning classification project that predicts whether a loan application is likely to be **Approved or Rejected** based on an applicant's financial and personal information.

Financial institutions receive numerous loan applications and need an efficient way to evaluate applicants. This project uses **Logistic Regression**, a supervised Machine Learning classification algorithm, to analyze applicant details and predict loan approval outcomes.

The model also estimates the probability of loan approval and rejection, providing a better understanding of its predictions.

## 🎯 Project Objective

The main objective of this project is to develop a Logistic Regression classification model that evaluates loan applicant information and predicts the likelihood of loan approval.

The project aims to:
- Understand the factors influencing loan approval decisions.
- Perform data preprocessing and exploratory data analysis.
- Identify relevant features for model training.
- Build and evaluate a Logistic Regression model.
- Predict loan approval outcomes for new applicants.
- Develop an interactive prediction interface using Gradio.

## 📊 Features Used

The prediction interface accepts the following applicant details:

- CIBIL Score
- Annual Income
- Loan Amount
- Loan Term
- Number of Dependents

## ⚙️ Project Workflow

1. **Data Collection:** Load and understand the loan approval dataset.
2. **Data Preprocessing:** Handle missing values, duplicates, data types, and prepare the dataset.
3. **Exploratory Data Analysis (EDA):** Analyze distributions, relationships, and patterns in the data.
4. **Feature Selection:** Select relevant input features for prediction.
5. **Train-Test Split:** Divide the dataset into training and testing sets.
6. **Feature Scaling:** Apply StandardScaler to standardize numerical features.
7. **Model Building:** Train a Logistic Regression classification model.
8. **Model Evaluation:** Evaluate performance using accuracy, precision, recall, F1-score, and confusion matrix.
9. **Prediction:** Predict loan approval outcomes for new applicant details.
10. **Deployment:** Build an interactive Gradio interface for real-time predictions.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- StandardScaler
- Gradio
- Jupyter Notebook

## 📈 Model Evaluation

The Logistic Regression model is evaluated using:

- Accuracy Score
- Precision Score
- Recall Score
- F1 Score
- Confusion Matrix
- Classification Report

These evaluation metrics help assess how effectively the model distinguishes between approved and rejected loan applications.

## 🚀 Application

An interactive Gradio interface allows users to enter applicant details and receive a predicted loan approval decision along with the corresponding class probabilities.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Implementing a supervised Machine Learning classification algorithm.
- Understanding Logistic Regression and probability-based predictions.
- Performing exploratory data analysis.
- Applying feature scaling using StandardScaler.
- Building an end-to-end Machine Learning workflow.
- Evaluating classification models.
- Integrating a trained Machine Learning model with Gradio.
