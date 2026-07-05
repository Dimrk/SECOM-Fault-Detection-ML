# 🏭 Manufacturing Defect Prediction using the UCI SECOM Dataset

## 📌 Project Overview

This project develops a machine learning pipeline to predict manufacturing defects using the **UCI SECOM semiconductor manufacturing dataset**. The dataset contains hundreds of sensor measurements collected during the semiconductor production process, where the objective is to classify whether a manufactured product is defective or non-defective.

The project demonstrates a complete data science workflow, including data preprocessing, dimensionality reduction, class imbalance handling, model training, and performance evaluation.

---

## 🎯 Objectives

- Analyze high-dimensional manufacturing sensor data.
- Handle missing values and noisy features.
- Reduce dimensionality using Principal Component Analysis (PCA).
- Address class imbalance using SMOTE.
- Train and compare machine learning models.
- Evaluate model performance using appropriate classification metrics.

---

## 📂 Dataset

**Dataset:** UCI SECOM Dataset

The dataset contains:

- **1,567 manufacturing samples**
- **590 process sensor features**
- Binary classification labels:
  - `-1` → Pass
  - `1` → Fail

The dataset represents a real semiconductor manufacturing process where defective products are relatively rare, making it a highly imbalanced classification problem.

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Imbalanced-learn (SMOTE)

---

## 🔄 Project Workflow

1. Load the SECOM dataset
2. Perform exploratory data analysis (EDA)
3. Handle missing values
4. Remove low-quality features
5. Standardize the dataset
6. Apply Principal Component Analysis (PCA)
7. Balance classes using SMOTE
8. Train machine learning models
9. Evaluate model performance
10. Compare results

---

## 🤖 Machine Learning Techniques

The notebook includes experiments with techniques such as:

- Principal Component Analysis (PCA)
- Support Vector Machine (SVM)
- Isolation Forest
- SMOTE (Synthetic Minority Oversampling Technique)

---

## 📊 Model Evaluation

Performance is evaluated using metrics including:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

These metrics help assess how effectively the models identify defective products while minimizing false predictions.

---

## 📁 Repository Structure

```
SECOM-Fault-Detection-ML/
│
├── Manufacturing_Defect_Prediction.ipynb
├── uci-secom.csv
├── README.md
└── .gitignore
```

---

## 🚀 Future Improvements

Potential extensions for this project include:

- XGBoost and LightGBM models
- Hyperparameter optimization
- Explainable AI using SHAP
- Deep Learning approaches
- Real-time manufacturing quality prediction dashboard
- Deployment using Streamlit

---

## 👩‍💻 Author

**Mangalsana Rajkumari**

Master's in Smart Manufacturing & AI

NIT Manipur | NAMTECH

---

## ⭐ Acknowledgements

- UCI Machine Learning Repository
- Scikit-learn Documentation
- Imbalanced-learn Documentation
