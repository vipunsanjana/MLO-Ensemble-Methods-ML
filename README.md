# 🤖 Ensemble Methods for Classification & Regression

This project demonstrates a variety of **Ensemble Learning techniques** for both **classification** and **regression** tasks using two datasets:

* 🏦 **Bank Dataset** → Customer classification
* 🏡 **Boston Housing Dataset** → House price regression

The implementation is done entirely in a **Jupyter Notebook**, showcasing **bagging, boosting, random forests, voting, and stacking** using scikit-learn, XGBoost, and mlxtend.

---

## 📌 Features

* Apply **Bagging, Random Forest, Extra Trees, AdaBoost, Gradient Boosting, and XGBoost**
* Perform **Voting (hard & soft) classifiers and regressors**
* Build **Stacking models** using scikit-learn and mlxtend
* Evaluate models using:

  * **Accuracy Score** (for classification)
  * **RMSE – Root Mean Squared Error** (for regression)

---

## 📂 Project Structure

```
MLO-Ensemble-Methods-ML/
│── data/
│    ├── Bank.CSV                                  # Bank dataset (classification)
│    └── Boston.CSV                                # Boston Housing dataset (regression)
│── MLO-Ensemble-Methods-Classification-Regression.ipynb   # Main Jupyter Notebook
│── requirements.txt                               # Dependencies
│── README.md                                      # Documentation
```

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/vipunsanjana/MLO-Ensemble-Methods-ML.git
cd MLO-Ensemble-Methods-ML

# Install dependencies (Python 3.8+ recommended)
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🚀 Usage

Open the notebook:

```bash
jupyter notebook MLO-Ensemble-Methods-Classification-Regression.ipynb
```

The notebook will:

* Load **Bank** & **Boston Housing** datasets
* Train and evaluate ensemble models
* Print evaluation metrics (Accuracy, RMSE)

---

## 📊 Example Output

### 🔹 Classification (Bank Dataset)

```
Accuracy (Random Forest): 0.91
Accuracy (XGBoost): 0.93
```

### 🔹 Regression (Boston Dataset)

```
Root Mean Squared Error (Gradient Boosting): 4.9
Root Mean Squared Error (XGBoost): 5.1
```

---

## 🛠️ Tech Stack

* Python 3.8+
* Jupyter Notebook
* pandas, numpy
* scikit-learn
* xgboost
* mlxtend
* matplotlib

---

## 👨‍💻 Author

**Vipun Sanjana**
*Software Engineer | Full Stack | ML & DevOps*

---
