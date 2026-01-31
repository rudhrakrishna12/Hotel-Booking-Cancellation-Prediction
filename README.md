# Hotel Booking Cancellation Prediction

## 📌 Project Overview
This project focuses on predicting whether a hotel booking will be **cancelled or not** using machine learning.  
The goal is to help hotels reduce revenue loss by identifying high-risk cancellations in advance.

---

## 📊 Dataset
- **Source:** Hotel booking dataset (real-world inspired)
- **Type:** Tabular data
- **Target Variable:** `is_canceled`
  - `1` → Booking was cancelled  
  - `0` → Booking was not cancelled

### Key Features:
- Hotel type (Resort / City)
- Lead time
- Number of adults, children, and babies
- Meal type
- Market segment
- Deposit type
- Previous cancellations
- Booking changes
- Average Daily Rate (ADR)

---

## 🛠️ Project Workflow
1. Exploratory Data Analysis (EDA)
2. Data Cleaning and Preprocessing
3. Feature Encoding and Scaling
4. Train-Test Split
5. Machine Learning Model Training
6. Model Evaluation
7. Model Saving and Deployment Preparation

---

## 🤖 Machine Learning Models Used
- Decision Tree Classifier  
*(chosen for interpretability and simplicity)*

### Evaluation Metrics:
- Accuracy
- Confusion Matrix
- Classification Report

---

## 📈 Results
- The model successfully learns patterns related to booking cancellations.
- Features like **lead time**, **previous cancellations**, and **deposit type** strongly influence predictions.

---

## 🚀 Deployment
- Trained model saved as a **pickle file**
- Deployed using **Gradio** for user-friendly interaction

---

## 🧰 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Gradio

---

## 📂 Repository Structure
