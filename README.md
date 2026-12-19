# ❤️ Heart Disease Prediction using Machine Learning

A beginner-friendly Jupyter Notebook that predicts heart disease with **Logistic Regression** and a **Decision Tree**, then compares the two models using Accuracy, Precision, Recall, Confusion Matrices and ROC curves.

> **Note:** This repository does **not** include a dataset. You upload your own Heart Disease CSV file every time you run the notebook.

---

## 📌 Project Overview

The notebook walks through a complete machine learning workflow:

1. Upload your own Heart Disease CSV dataset
2. Explore the data and identify the target column automatically
3. Clean the data (missing values, duplicates, invalid values)
4. Scale and encode features using a Scikit-learn Pipeline
5. Train Logistic Regression and Decision Tree models
6. Evaluate with Accuracy, Precision and Recall
7. Visualize Confusion Matrices
8. Plot ROC curves and compare AUC scores
9. Show a final comparison based on the calculated results

---

## ✨ Features

- **Works in Google Colab and local Jupyter** – the upload cell detects where it is running.
- **Automatic target detection** – recognizes common names such as `target`, `HeartDisease`, `output` and `num`. If it can't find one, it asks you to type it.
- **Data cleaning** – missing-value report, duplicate removal, removal of ID or empty columns, and detection of impossible values.
- **No data leakage** – median/mode imputation, `StandardScaler` and one-hot encoding are all inside Pipelines and fitted on the training data only.
- **Binary and multi-class support** – multi-class targets use weighted metrics and one-vs-rest ROC.
- **Clear error messages** for wrong file types, empty files, missing paths and invalid target columns.
- **Simple explanations** of every metric and chart in plain English.

---

## 🛠️ Technologies Used

| Library | Purpose |
|---|---|
| Pandas | Loading and cleaning data |
| NumPy | Numerical operations |
| Matplotlib | Charts |
| Seaborn | Confusion matrix heatmaps |
| Scikit-learn | Pipelines, models and metrics |

---

## 📁 Repository Structure

```
.
├── Heart_Disease_Prediction.ipynb   # The complete project
└── README.md
```

---

## 📊 Dataset Requirements

Bring any Heart Disease dataset in **CSV format** (for example, the UCI Heart Disease data or a similar Kaggle dataset).

- One row per patient.
- Several feature columns (age, cholesterol, blood pressure, etc.).
- One **target column** showing heart disease status.
- The target should have between 2 and 10 distinct values (usually `0`/`1`).

The dataset is **never** generated, downloaded or stored by this project.

---

## 🚀 How to Run

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and select `Heart_Disease_Prediction.ipynb`.
3. Run the cells from top to bottom.
4. When the upload cell runs, click **Choose Files** and select your CSV.

### Option 2: Local Jupyter Notebook

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. Install the requirements
pip install pandas numpy matplotlib seaborn scikit-learn notebook

# 3. Start Jupyter
jupyter notebook
```

Open `Heart_Disease_Prediction.ipynb`, run the cells from top to bottom, and type the path of your CSV file when asked (for example `data/heart.csv`).

**Requirements:** Python 3.8+ and Scikit-learn **1.2 or newer**.

---

## 🔍 Notebook Sections

| # | Section | What it does |
|---|---|---|
| 1 | Import Libraries | Loads all required libraries |
| 2 | Upload and Load Dataset | Uploads the CSV, shows the first rows, shape, columns and data types, and identifies the target and the numerical and categorical columns |
| 3 | Data Cleaning and Feature Scaling | Cleans the data, splits it 80/20 and builds the preprocessing pipeline |
| 4 | Train Models | Trains Logistic Regression and a Decision Tree |
| 5 | Evaluate Performance | Accuracy, Precision and Recall comparison table |
| 6 | Confusion Matrices | One heatmap per model |
| 7 | ROC Curves | Both models in one chart with AUC scores |
| 8 | Final Results | Full summary and the better model based on the calculated metrics |

---

## 🧠 Preprocessing and Models

**Preprocessing pipeline (fitted on training data only)**

| Column type | Steps |
|---|---|
| Numerical | Median imputation → StandardScaler |
| Categorical | Mode imputation → One-Hot Encoding |

**Train-test split:** 80% training, 20% testing, `random_state=42`, stratified when the classes allow it.

**Models**

- `LogisticRegression(max_iter=1000, random_state=42)`
- `DecisionTreeClassifier(max_depth=5, random_state=42)`

---

## 📏 Evaluation Metrics (Simple English)

- **Accuracy** – Out of all patients, how many predictions were correct?
- **Precision** – When the model predicts heart disease, how often is it right?
- **Recall** – Out of all patients who really have heart disease, how many did the model find?
- **Confusion Matrix** – A table showing correct predictions and mistakes for each class.
- **ROC Curve and AUC** – Shows how well a model separates sick from healthy patients. An AUC of 1.0 is perfect and 0.5 is random guessing.

All results are calculated from your own dataset when you run the notebook, so they will differ from dataset to dataset.

---

## ⚠️ Limitations

- Results depend entirely on the dataset you upload and on a single train-test split.
- This project is for **learning and demonstration purposes only**. It is **not** a medical tool and must not be used for real diagnosis or treatment decisions.

---

## 🔮 Possible Improvements

- Cross-validation for more reliable scores
- Hyperparameter tuning
- Additional algorithms for comparison

---

## 📄 License

Add a license of your choice (for example MIT) by creating a `LICENSE` file in the repository.

---

## 🙋 Author

**<Your Name>** – [GitHub](https://github.com/<your-username>)

If you found this project helpful, consider giving it a ⭐.
