# 🧠 End-to-End Machine Learning Pipeline  
### AI & ML Internship – Task 15

This project demonstrates how to build a complete **end-to-end Machine Learning pipeline** using Scikit-learn.  
The objective is to understand how ML models are built in real production environments — from data preprocessing to model saving.

---

## 📌 Project Overview

In this task, we:

- Loaded a real-world dataset
- Performed preprocessing using `ColumnTransformer`
- Built a complete `Pipeline`
- Trained a Logistic Regression model
- Evaluated performance using classification metrics
- Saved the trained pipeline as a `.pkl` file

This ensures a clean, reusable, and deployment-ready ML workflow.

---

## 📂 Dataset Used

**Breast Cancer Wisconsin Dataset** (from `sklearn.datasets`)

- Total Samples: 569  
- Features: 30 numerical features  
- Target:
  - `0` → Malignant  
  - `1` → Benign  

This is a binary classification problem.

---

## 🛠 Technologies & Libraries

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
  - Pipeline  
  - ColumnTransformer  
  - StandardScaler  
  - LogisticRegression  
- Pickle (Model Saving)  
- Jupyter Notebook / Google Colab  

---

## 🔄 Workflow Steps

### 1️⃣ Data Loading
Loaded dataset using `load_breast_cancer()`.

### 2️⃣ Feature & Target Separation
Separated input features (X) and output variable (y).

### 3️⃣ Preprocessing
- Applied `StandardScaler` to numerical features.
- Used `ColumnTransformer` to manage transformations.

### 4️⃣ Pipeline Creation
Combined preprocessing and model into one unified pipeline:

Preprocessing → Logistic Regression Model

### 5️⃣ Train-Test Split
- 80% Training Data
- 20% Testing Data
- Random state for reproducibility

### 6️⃣ Model Training
Trained pipeline using `.fit()`.

### 7️⃣ Model Evaluation
Evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

---

## 📊 Model Performance

- ✅ Accuracy: ~95%+
- ✅ Strong Precision & Recall
- ✅ Balanced F1-Score

The model performs well for binary classification.

---

## 💾 Saved Model

The trained pipeline is saved as:

breast_cancer_pipeline.pkl

This file contains:
- Preprocessing steps
- Trained model

### How to Load and Use the Model

```python
import pickle

with open("breast_cancer_pipeline.pkl", "rb") as f:
    model = pickle.load(f)

prediction = model.predict(new_data)
```

No need to manually scale or preprocess data — the pipeline handles everything.

---

## 🎯 Key Concepts Covered

- What is an ML Pipeline?
- How pipelines prevent data leakage
- Use of ColumnTransformer
- Difference between manual preprocessing and pipeline
- Model evaluation metrics
- Saving ML models for deployment

---

## 📁 Repository Structure

AIML-Task-15-ML-Pipeline/
│
├── Task15_ML_Pipeline.ipynb  
├── breast_cancer_pipeline.pkl  
├── README.md  

---

## 🚀 Final Outcome

✔ Built a production-style ML pipeline  
✔ Prevented data leakage  
✔ Automated preprocessing + model training  
✔ Evaluated model performance  
✔ Saved model for future deployment  
