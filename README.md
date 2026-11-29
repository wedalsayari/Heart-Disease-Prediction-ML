# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Overview

This project focuses on predicting heart disease using Machine Learning algorithms based on the UCI Heart Disease Dataset. Different classification models were developed, trained, and evaluated to compare their performance and identify the most effective approach for heart disease prediction.

---

## 🎯 Project Objectives

- Predict the presence of heart disease using patient medical data.
- Compare the performance of multiple Machine Learning algorithms.
- Evaluate each model using standard classification metrics.
- Analyze model strengths and limitations.

---

## 📊 Dataset

The project uses the **UCI Heart Disease Dataset**, which includes patient information such as:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Maximum Heart Rate
- Exercise-Induced Angina
- ST Depression
- Number of Major Vessels
- Thalassemia

---

## 🤖 Machine Learning Models

The following algorithms were implemented and compared:

- 🌳 Decision Tree
- 🌲 Random Forest
- 👥 K-Nearest Neighbors (K-NN)

---

## 📈 Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score

### Results Summary

Evaluated on a held-out test set of 184 patients (20% stratified split, `random_state=42`) across 5 severity classes (0 = no disease, 4 = most severe).

| Model | Accuracy | Weighted F1 | Macro F1 |
|---|---|---|---|
| Decision Tree | 0.55 | 0.55 | 0.40 |
| k-NN | 0.55 | 0.51 | 0.31 |
| Random Forest | 0.62 | 0.60 | 0.37 |

- Random Forest performed best overall. A majority-class baseline (always predicting "no disease") scores about 0.45 accuracy.
- All models struggle with the rare severe classes (3 and 4, with only 21 and 6 test samples).
- Limitations: a single train/test split and default hyperparameters. Next steps: cross-validation, hyperparameter tuning, and a binary (disease vs. no disease) formulation.

---

## 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📂 Repository Contents

- 📓 Machine Learning Notebook (.ipynb)
- 📄 Project Report (.pdf)

> Note: the PDF report was written before a data-leakage fix; the corrected results are in the Results Summary above.

---

## 👩‍💻 My Contribution

- Data preprocessing and cleaning.
- Exploratory Data Analysis (EDA).
- Training and testing Machine Learning models.
- Comparing algorithm performance.
- Evaluating model accuracy using classification metrics.
- Preparing the project documentation and report.

---

## 🎓 Academic Information

**University:** Najran University

**Major:** Information Systems

**Project Type:** Machine Learning

---

## 📬 Contact

**WED ALSAIARI**

GitHub: https://github.com/wedalsayari

LinkedIn: https://www.linkedin.com/in/wed-alsaiari-b41933452

## 🔗 Project Links

- [View Google Colab Notebook](https://colab.research.google.com/drive/1xD-i6ljShEYGCzO1RgABqAOoecAgMtUi?usp=sharing)