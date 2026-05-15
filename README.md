# 🚢 Titanic Embarkation Prediction — A Different Take on a Classic Dataset

Most people use the Titanic Dataset to predict passenger survival.

This project explores a different question:

> Can we predict where a passenger boarded the Titanic using socio-economic indicators like Fare, Passenger Class, and Age?

Instead of building another survival model, this project focuses on predicting the **Port of Embarkation (`Embarked`)** through feature engineering, preprocessing, and classification modeling.

---

# 📌 Problem Statement

The Titanic dataset has been extensively used for binary classification tasks.

This project reimagines the dataset as a **multi-class classification challenge** by predicting passenger embarkation locations:

* **C** → Cherbourg
* **Q** → Queenstown
* **S** → Southampton

The idea was to investigate whether passenger demographics and ticket-related information can indirectly reveal geographic boarding patterns.

---

# 🧠 Key Concepts Explored

## ✅ Feature Engineering

* Extracting meaningful insights from:

  * Fare
  * Pclass
  * Age
  * Cabin information

## ✅ Data Cleaning

* Handling missing values
* Feature clipping
* Encoding categorical variables
* Removing unnecessary noise

## ✅ Exploratory Data Analysis

Analyzed relationships between:

* Fare vs Pclass
* Passenger distribution
* Embarkation trends

Visualizations helped identify how ticket pricing correlated with passenger origin patterns.

---

# ⚙️ Models Used

## 🌲 Random Forest Classifier

Accuracy Achieved:

> 🎯 **70.48%**

### Why it performed well:

* Handles non-linearity effectively
* Captures complex feature interactions
* Reduces overfitting using ensemble learning

---

## 📉 Logistic Regression

Accuracy Achieved:

> 📊 **68.57%**

### Why it was useful:

* Strong baseline model
* Easy interpretability
* Fast training and evaluation

---

# 📊 Tech Stack

* 🐍 Python
* 📊 Pandas
* 🔢 NumPy
* 🤖 Scikit-Learn
* 📈 Matplotlib

---

# 🔍 Interesting Observation

One of the most interesting findings was the relationship between:

💰 **Fare**
and
🎟️ **Passenger Class**

Higher fares often correlated with specific embarkation points, indirectly acting as a geographic indicator.

This reinforced how feature relationships can uncover hidden patterns even in well-known datasets.

---

# 📂 Project Structure

```bash id="y7m84w"
├── data/
├── notebooks/
├── models/
├── images/
├── README.md
└── requirements.txt
```

---

# ▶️ Installation & Usage

## Clone Repository

```bash id="a1h9tr"
git clone <your-repository-link>
cd titanic-embarkation-prediction
```

## Install Dependencies

```bash id="rx7d7f"
pip install -r requirements.txt
```

## Run Notebook

```bash id="g7x2q5"
jupyter notebook
```

---

# 🚀 Future Improvements

* Hyperparameter tuning
* XGBoost implementation
* Advanced feature engineering
* Web app deployment using Flask or Streamlit
* Model explainability using SHAP

---

# 💡 Final Takeaway

The Titanic dataset has been explored thousands of times.

But this project proved something important:

> Innovation in Data Science doesn’t always come from new datasets.
> Sometimes it comes from asking better questions.

---

# ⭐ If You Like This Project

Feel free to:

⭐ Star the repository
🍴 Fork the project
💡 Share feedback or improvements

---

# 📬 Connect

Open to discussions on:

* Machine Learning
* Feature Engineering
* Data Analytics
* AI Projects 🚀


# rf-vs-logistic-by-using-titanic-with-noise-ml-model
tested
