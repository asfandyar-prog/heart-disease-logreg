# 🩺 Heart Disease Prediction using Logistic Regression (From Scratch + Scikit-Learn)
This project implements a **Logistic Regression model from scratch using NumPy**, trained on the **Heart Disease dataset** from Kaggle. It compares the performance of this custom-built model with Scikit-Learn’s `LogisticRegression`, achieving over **97% accuracy** with gradient descent optimization.

## 🚀 Project Overview
**Goal:** Predict whether a person is likely to have heart disease (`target = 1`) or not (`target = 0`) based on medical attributes.

**Techniques Covered:**
- Logistic Regression built *from scratch* using NumPy  
- Gradient Descent optimization  
- Sigmoid activation & Cross-Entropy loss  
- Feature scaling with `StandardScaler`  
- Comparison with Scikit-Learn Logistic Regression  
- Performance evaluation: Accuracy, Confusion Matrix, F1-Score  

## 📘 Dataset
**Source:** [Kaggle – Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)

**Features Used:**
Age, Sex, ChestPainType, RestingBP, Cholesterol,
FastingBS, RestingECG, MaxHR, ExerciseAngina,
Oldpeak, ST_Slope, HeartDisease

Categorical features were encoded, and numeric features were standardized.

## 📊 Results
| Model | Accuracy |
|--------|-----------|
| Logistic Regression (Scratch) | **97.36 %** |
| Scikit-Learn LogisticRegression | **98.24 %** |



Author

Asfand Yar
BSc Computer Science — University of Debrecen 🇭🇺
Quantum computing course instructor,
Lead Organizer IBM Qiskit Fall Fest 2025 | Quantum & AI Enthusiast


https://www.linkedin.com/in/asfand-yar-3966b8291/




