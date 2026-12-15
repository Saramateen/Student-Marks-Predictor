<div align="center">

# 📊 Student Marks Predictor

### Predicting academic scores from daily study hours using Linear Regression

![Python](https://img.shields.io/badge/Python-3.11-18181B?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-18181B?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-18181B?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-18181B?style=for-the-badge&logo=scikit-learn&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Saramateen/Student-Marks-Predictor/blob/main/student_marks_prediction.ipynb)

</div>

---

## 📖 Overview

A supervised machine learning notebook that estimates a student's expected exam score based on their study duration. Using **Simple Linear Regression**, it models the direct linear relationship between daily study hours and resulting marks, then provides an interactive prompt to test custom inputs.

---

## ✨ Key Highlights

* **☁️ Remote Dataset Loading:** Fetches `student_info.csv` directly from GitHub via `pandas`, removing the need for manual local file setup.
* **🧹 Automated Data Cleaning:** Identifies missing entries (5 null values in `study_hours`) and imputes them using the column mean.
* **📈 Visual Correlation Analysis:** Plots a grid-aligned yellow scatter plot (`Study Hours vs Student Marks`) with `matplotlib` to inspect the linear trend before training.
* **⚡ Validated Live Predictions:** Prompts for custom study hours, enforces a valid `4 – 12` hour window, and returns a score rounded to two decimal places.

---

## 📋 Dataset Summary

The dataset (`student_info.csv`) is loaded directly from the repository and consists of two numerical columns:

| Column | Role | Description |
| :--- | :--- | :--- |
| `study_hours` | Independent Variable (`X`) | Number of hours spent studying |
| `student_marks` | Dependent Variable (`y`) | Corresponding exam score achieved |

---

## 🧠 Model Architecture & Training

| Parameter | Configuration |
| :--- | :--- |
| **Algorithm** | `LinearRegression` (`sklearn.linear_model`) |
| **Train / Test Split** | `80%` Training / `20%` Testing (`test_size=0.2`, `random_state=0`) |
| **Learned Slope (`coef_`)** | `3.93` |
| **Learned Intercept (`intercept_`)** | `50.45` |

---

## 🛠️ Tech Stack

Dependencies are listed in `requirements.txt` (built with **Python 3.11.0**):

* **`pandas`** — Loading the CSV dataset, imputing missing values, and separating features from the target.
* **`numpy`** — Core numerical array support.
* **`matplotlib`** — Rendering the scatter plot and grid visualization.
* **`scikit-learn`** — Splitting the dataset (`train_test_split`) and fitting the `LinearRegression` model.

---

## 🚀 How to Use

Run the notebook cells sequentially (either locally or via the **Open In Colab** badge above). The final cell prompts for input:


