# Bank Customer Subscription Prediction

## 1. Project Overview

This project uses Machine Learning classification algorithms to predict whether a bank customer will subscribe to a term deposit based on customer information and marketing campaign details.

## 2. Objective

To analyse customer data, identify subscription patterns and develop classification models that predict customer subscription outcomes.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 4. Dataset

**Dataset:** Bank Marketing Dataset

**Source:** UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/222/bank+marketing

The dataset contains customer information and marketing campaign details.

Target variable:
- Yes (1): Customer subscribed.
- No (0): Customer did not subscribe.

## 5. Machine Learning Algorithms

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## 6. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

A comparison was performed to identify the best-performing model.

## 7. Project Workflow

1. Dataset collection and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis
4. Data visualisation
5. Feature encoding and scaling
6. Training three classification models
7. Model evaluation and comparison
8. Prediction for a new customer

## 8. Project Structure

```text
Bank_Customer_Subscription_Prediction/
│
├── data/
│   └── bank-full.csv
│
├── outputs/
│   ├── customer_subscription_distribution.png
│   ├── subscription_by_age.png
│   ├── subscription_by_job.png
│   ├── subscription_by_education.png
│   ├── model_comparison.png
│   └── confusion_matrix.png
│
├── Bank_Subscription_Prediction.ipynb
├── requirements.txt
└── README.md
```

## 9. How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook using Google Colab or Jupyter Notebook.
4. Upload the dataset if required.
5. Run all cells in order.

## 10. Conclusion

This project demonstrates how Machine Learning classification algorithms can be applied to bank marketing data to predict customer subscription outcomes. It also demonstrates data preprocessing, exploratory analysis, model evaluation and comparison.

## 11. Author

Sahithi Bandoju

GitHub: https://github.com/Sahithibandoju