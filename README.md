# 🎓 Student Score Prediction

A beginner machine learning project that predicts a student's exam score based on the number of hours they studied, using **Linear Regression**.

---

## 📌 Problem Statement

Can we predict how much a student will score in an exam based on how many hours they studied? This project builds a simple Linear Regression model to answer that question.

---

## 📂 Dataset

- **Source:** [Student Study Hours — Kaggle](https://www.kaggle.com/datasets/himanshunakrani/student-study-hours)
- **Size:** 25 rows × 2 columns
- **Features:**
  - `Hours` — Number of hours studied (input)
  - `Scores` — Exam score achieved (target/output)

---

## 🔍 Project Pipeline

```
Load Dataset
     ↓
Exploratory Data Analysis (EDA)
     ↓
Visualize Relationship (Scatter Plot)
     ↓
Train / Test Split (80% / 20%)
     ↓
Train Linear Regression Model
     ↓
Evaluate (MAE, MSE, RMSE, R²)
     ↓
Visualize Predictions
```

---

## 🧠 Algorithm Used

**Linear Regression** — chosen because the scatter plot of Hours vs Scores showed a clear, roughly linear relationship. The model finds the best-fit line through the data.

**Line Equation learned by the model:**
```
Score = 9.68 × Hours + 2.83
```
This means every additional hour of study adds approximately **9.68 marks** to the predicted score.

---

## 📊 Results

| Metric | Value | Meaning |
|--------|-------|---------|
| MAE | 3.92 | Predictions are off by ~4 marks on average |
| MSE | 18.94 | Mean of squared errors |
| RMSE | 4.35 | Similar to MAE but penalizes larger errors more |
| **R² Score** | **0.967** | Model explains **96.7%** of the variation in scores ✅ |

---

## 📈 Visualizations

**1. Raw Data — Hours vs Score**

Scatter plot showing a strong positive linear relationship between study hours and exam scores.

**2. Actual vs Predicted**

Blue dots = actual test scores | Red line = model's predicted line

---

## 💡 Key Learnings

- Implemented a complete end-to-end ML pipeline for the first time
- Understood why Linear Regression suits this problem (linear trend in data)
- Learned the difference between MAE, MSE, RMSE, and R² and what each tells you
- Understood why Logistic Regression is **not** suitable here — it's a classification algorithm, not a regression one (target is a continuous number, not a category)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Programming language |
| Pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | ML model training and evaluation |
| Kaggle Notebooks | Development environment (no GPU needed) |

---

## 🚀 How to Run

1. Open [Kaggle Notebooks](https://www.kaggle.com/)
2. Add the dataset: `himanshunakrani/student-study-hours`
3. Copy the notebook code and run all cells top to bottom

Or clone this repo and run locally:
```bash
pip install pandas numpy matplotlib scikit-learn
python student_score_prediction.py
```

---

## 📁 Project Structure

```
student-score-prediction/
│
├── student_score_prediction.ipynb   # Main Kaggle notebook
├── README.md                        # This file
```

---

## 🔮 What I'd Improve Next

- Use a larger, more realistic dataset with more features (attendance, sleep hours, etc.)
- Add more EDA — distribution plots, outlier detection
- Compare with other regression models (Ridge, Lasso) to see if they perform better
- Add cross-validation instead of a single train/test split for more reliable evaluation

---

*This is Project 1 of my 9-project ML learning roadmap. Built while learning Machine Learning from scratch.*