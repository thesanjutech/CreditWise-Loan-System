# 💳 CreditWise Loan System

A Machine Learning project that predicts whether a customer's loan application should be **Approved** or **Rejected** based on financial, personal, and credit-related information.

---

## 📌 Project Overview

Financial institutions receive thousands of loan applications every day. Manual verification is often time-consuming and may lead to inconsistent decisions.

The **CreditWise Loan System** uses Machine Learning to analyze historical loan application data and predict whether a loan should be approved or rejected. The goal is to make the loan approval process faster, more accurate, and less biased.

---

## 🎯 Problem Statement

A financial company wants to automate its loan approval process. The existing manual system can reject eligible customers and approve risky applicants.

This project builds a Machine Learning model that learns patterns from previous loan records and predicts the loan approval status before final human verification.

---

## 📂 Dataset Features

The dataset contains applicant information such as:

* Applicant Income
* Co-applicant Income
* Employment Status
* Age
* Marital Status
* Number of Dependents
* Credit Score
* Existing Loans
* Debt-to-Income (DTI) Ratio
* Savings
* Collateral Value
* Loan Amount
* Loan Term
* Loan Purpose
* Property Area
* Education Level
* Gender
* Employer Category
* **Target:** Loan Approved (1 = Approved, 0 = Rejected)

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📊 Project Workflow

1. Load the dataset
2. Explore and understand the data
3. Handle missing values
4. Perform Exploratory Data Analysis (EDA)
5. Visualize important features
6. Remove unnecessary columns
7. Encode categorical variables
8. Prepare the dataset for Machine Learning

---

## 📈 Exploratory Data Analysis

The notebook includes visualizations such as:

* Loan Approval Distribution
* Income Distribution
* Credit Score Analysis
* Boxplots for Outlier Detection
* Feature-wise comparison with Loan Approval

---

## 📁 Project Structure

```text
CreditWise-Loan-System/
│
├── proj1_credit_wise.ipynb
├── loan_approval_data.csv
├── CreditWise Loan System.pdf
└── README.md
```

---

## ▶️ How to Run

1. Clone this repository.

```bash
git clone <repository-link>
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open the notebook.

```bash
jupyter notebook
```

4. Run all notebook cells sequentially.

---

## 🚀 Future Improvements

* Train and compare multiple Machine Learning models
* Hyperparameter tuning
* Improve prediction accuracy
* Deploy the model using Flask or Streamlit
* Build a responsive web interface
* Add real-time loan prediction

---

## 👨‍💻 Author

**Sanju Rani**

BCA Student | Python & Machine Learning Enthusiast

---

## ⭐ If you found this project useful

Please give this repository a **Star ⭐** and feel free to fork it for learning purposes.
