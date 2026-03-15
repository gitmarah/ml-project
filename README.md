# Machine Learning Project: Marketing Prediction & Fraud Detection

## Overview

This project demonstrates the application of machine learning techniques for **predictive modeling** and **anomaly detection** using real-world datasets.

The project implements two different machine learning approaches:

1. **Customer Response Prediction**
   - Predict whether a customer will subscribe to a bank term deposit after a marketing campaign.

2. **Credit Card Fraud Detection**
   - Detect suspicious transactions using anomaly detection techniques.

The goal of the project is to show how machine learning can be applied to solve real-world problems in **marketing analytics** and **financial fraud detection**.

---

## Machine Learning Algorithms Used

### 1. Gradient Boosting Classifier

The predictive model for customer response is implemented using **GradientBoostingClassifier** from Scikit-Learn.

This algorithm is an **ensemble learning method** that builds multiple decision trees sequentially to improve prediction accuracy.

It is used to predict whether a customer will subscribe to a term deposit based on marketing campaign data.

---

### 2. Isolation Forest

Fraud detection is implemented using **Isolation Forest**, an unsupervised anomaly detection algorithm.

Isolation Forest identifies unusual data points that differ significantly from normal transaction patterns.

This technique is commonly used in fraud detection systems because fraudulent transactions are typically **rare anomalies** within large datasets.

---


---

## Datasets Used

### Bank Marketing Dataset

This dataset contains marketing campaign information from a Portuguese banking institution.

The objective is to predict whether a client will subscribe to a **term deposit** based on attributes such as:

- Age
- Job
- Marital status
- Education
- Previous marketing campaign results
- Economic indicators

---

### Credit Card Fraud Detection Dataset

This dataset contains credit card transactions made by European cardholders.

Dataset characteristics:

- Total transactions: **284,807**
- Fraudulent transactions: **492**
- Highly imbalanced dataset

The dataset includes:

- 28 anonymized features (V1 – V28)
- Transaction time
- Transaction amount
- Class label indicating fraud or normal transaction

---

## Important Notice About `creditcard.csv`

The **credit card fraud dataset is provided as a compressed archive file**.

File included in this repository:

```
creditcard.zip
```

Before running the program, you **must extract the dataset**.

### Steps

1. Locate the file:

```
data/creditcard.zip
```

2. Extract it.

3. Ensure the following file exists:

```
data/creditcard.csv
```

The program expects the dataset to be available as:

```
creditcard.csv
```

If the file is not extracted, the program will not run correctly.

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/machine-learning-project.git
cd machine-learning-project