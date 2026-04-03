# 🛡️ Credit Card Fraud Detection App

## 📌 Overview

This project is a **Machine Learning web application** built using Streamlit to detect fraudulent credit card transactions.

The model predicts whether a transaction is **Fraudulent 🚨** or **Legitimate ✅** based on input features.

---

## 🚀 Features

* Real-time fraud prediction
* Simple and interactive UI
* Uses trained ML model (XGBoost / similar)
* Displays probability of fraud
* Shows performance metrics (ROC-AUC, Precision, Recall)

---

## 🧠 Model Details

* Algorithm: Machine Learning Classifier
* Evaluation Metric: ROC-AUC Score (0.95+)
* Handles imbalanced data (Fraud detection problem)

---

## 📂 Project Structure

```
├── app.py
├── fraud_model.pkl
├── scaler.pkl
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Locally

```bash
streamlit run app.py
```

---

## 🌐 Deployment

Deployed using Streamlit Cloud.

Steps:

1. Push code to GitHub
2. Connect repository to Streamlit Cloud
3. Deploy app

---

## 📊 Input Features

* Time
* Amount
* PCA Features (V3, V7, V10)

---

## 📈 Output

* Fraud Probability
* Prediction:

  * 🚨 Fraud
  * ✅ Legitimate

---

## 🛠️ Tech Stack

* Python
* Streamlit
* Scikit-learn
* Joblib
* NumPy, Pandas

---

## 💡 Future Improvements

* Add more feature inputs
* Improve UI
* Use deep learning models
* Add real-time database

---

## 👩‍💻 Author

Nitika
