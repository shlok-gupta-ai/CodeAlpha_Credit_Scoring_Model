# 💳 Credit Scoring Model using Machine Learning

## 📌 Project Overview

This project develops a **Credit Scoring Model** using Machine Learning to predict whether a customer is a **good** or **bad** credit risk based on their financial and demographic information.

The project follows a complete end-to-end machine learning workflow, including data understanding, exploratory data analysis (EDA), data preprocessing, model training, evaluation, and comparison.


## 🎯 Problem Statement

Financial institutions need to assess a customer's creditworthiness before approving loans. Incorrect decisions can lead to financial losses due to loan defaults.

The objective of this project is to build and compare multiple machine learning models that can accurately classify customers based on their credit risk.


## 📂 Dataset

**Dataset Name:** German Credit Dataset

The dataset contains customer information such as:

* Credit Duration
* Credit Amount
* Credit History
* Purpose of Loan
* Employment Duration
* Savings Account Status
* Age
* Housing
* Job
* Number of Existing Credits
* Telephone
* Foreign Worker Status
* Credit Risk (Target Variable)


## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## 📁 Project Structure

```text
Credit-Scoring-Model/
│
├── data/
│   └── german_credit_data.csv
│
├── notebook/
│   └── Credit_Scoring_Model.ipynb
│
├── images/
│
├── README.md
├── requirements.txt
├── .gitignore
```


## 🔄 Project Workflow

1. Import Required Libraries
2. Load Dataset
3. Dataset Understanding
4. Exploratory Data Analysis (EDA)
5. Data Preprocessing
6. Logistic Regression
7. Decision Tree Classifier
8. Random Forest Classifier
9. Model Comparison
10. Feature Importance Analysis
11. Conclusion


## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Credit Risk Distribution
* Age Distribution
* Credit Amount Distribution
* Loan Purpose Distribution
* Housing Distribution
* Credit Risk vs Credit Amount
* Correlation Heatmap



## 🤖 Machine Learning Models

The following classification models were implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier



## 📈 Model Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Classification Report
* Confusion Matrix



## 🏆 Results

The performance of all three machine learning models was compared using multiple evaluation metrics.

Among the evaluated models, the best-performing model was selected based on its overall classification performance.



## 🚀 Future Improvements

Possible enhancements include:

* Hyperparameter tuning using GridSearchCV
* Cross-validation
* Testing additional ensemble algorithms (XGBoost, LightGBM, CatBoost)
* Model deployment using Streamlit or Flask
* Evaluation on larger and more diverse credit datasets


## ▶️ How to Run the Project

1. Clone the repository.

git clone <repository-url>


2. Navigate to the project directory.

cd Credit-Scoring-Model


3. Install the required libraries.

pip install -r requirements.txt


4. Open the Jupyter Notebook.

jupyter notebook


5. Run all notebook cells sequentially.


## 👨‍💻 Author

**Shlok Gupta**

Computer Science Engineering Student

Interested in Artificial Intelligence, Machine Learning, Data Science, and Data Analytics.


## ⭐ If you found this project helpful, consider giving it a star on GitHub!
