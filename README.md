# Kaggle - Intro to Machine Learning

This repository contains my notes, exercises, and solutions from the **Kaggle Learn - Intro to Machine Learning** course.  
It covers the core concepts of building, evaluating, and improving machine learning models using Python and scikit-learn.

---

## 📚 Course Overview

The **Intro to ML** course teaches the fundamental workflow for supervised learning:
1. **Define** the problem
2. **Fit** the model on training data
3. **Predict** on unseen data
4. **Evaluate** using performance metrics

---

## 📝 Topics Covered

### 1. How Models Work
- Difference between **model fitting** and **prediction**.
- Supervised learning workflow: Train → Predict → Evaluate.
- Using **scikit-learn**'s `DecisionTreeRegressor`.

### 2. Basic Data Exploration
- Using **Pandas** for data loading and inspection.
- Understanding `.describe()` and `.columns`.
- Identifying missing values and data ranges.

### 3. Your First Machine Learning Model
- Selecting **features** and **target** variables.
- Fitting a Decision Tree model.
- Viewing predictions vs. actual values.

### 4. Model Validation
- The problem with in-sample scores.
- Using `train_test_split()` to create **training** and **validation** sets.
- Evaluating with **Mean Absolute Error (MAE)**.

### 5. Underfitting & Overfitting
- Controlling model complexity using `max_leaf_nodes`.
- Finding optimal tree size using a custom `get_mae()` function.
- Balancing bias and variance.

### 6. Random Forests
- Introduction to **ensemble learning**.
- Combining multiple decision trees to reduce overfitting.
- Comparing Decision Tree vs. Random Forest MAE.

### 7. Machine Learning Competitions
- Submitting predictions to Kaggle competitions.
- Example: **House Prices - Kaggle Learn Competition**.

---

## 🛠️ Tech Stack
- **Python 3**
- **Pandas** – Data manipulation
- **scikit-learn** – ML algorithms and metrics
- **Jupyter Notebook** – Interactive coding
- **Matplotlib / Seaborn** (optional for visualizations)

---

```markdown
## 📂 Repository Structure
├── notebooks/
│   ├── 01_how_models_work.ipynb
│   ├── 02_basic_data_exploration.ipynb
│   ├── 03_first_ml_model.ipynb
│   ├── 04_model_validation.ipynb
│   ├── 05_underfitting_overfitting.ipynb
│   ├── 06_random_forests.ipynb
│   ├── 07_competition_submission.ipynb
├── data/
│   ├── melb_data.csv
│   ├── train.csv
│   ├── test.csv
├── README.md

```
---
## 🏆 Key Learnings
	•	Always validate models on unseen data.
	•	MAE is a good starting metric for regression.
	•	Control model complexity to avoid underfitting/overfitting.
	•	Random Forests usually outperform single Decision Trees.

## 📜 Certificate
This repository is based on the **Kaggle Learn - Intro to Machine Learning** certificate course by Dan Becker.

📄 **Certificate Link:** [View My Certificate](https://www.kaggle.com/learn/certification/deep841/intro-to-machine-learning)
