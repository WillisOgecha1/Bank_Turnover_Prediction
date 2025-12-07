📘 Bank Customer Churn Prediction using Deep Learning

Can you predict if bank customers will churn in the next cycle?

This project builds a machine learning system to predict customer turnover (churn) for a bank using TensorFlow-based Artificial Neural Networks (ANN).
It includes full EDA, feature engineering, model training, and evaluation.

🚀 Project Overview

Customer churn is one of the most critical problems in the banking sector. Retaining existing customers is more profitable than acquiring new ones. This project develops a predictive model to identify customers likely to churn, enabling targeted retention strategies.

Key Objectives:

Perform exploratory data analysis (EDA) on customer demographics and behavior

Preprocess data for machine learning

Build a custom ANN model using TensorFlow/Keras

Evaluate the model using precision, recall, F1-score, confusion matrix, and accuracy

Derive insights to support business decisions

🧠 Technologies & Tools Used

Python 3

Pandas, NumPy

Matplotlib, Seaborn

TensorFlow / Keras

Scikit-learn

📊 Exploratory Data Analysis

The notebook performs:

Missing value analysis

Distribution analysis for key variables

Correlation heatmaps

Churn vs. categorical/continuous variables

Outlier detection

Feature selection & importance understanding

🔧 Data Preprocessing

Steps include:

Encoding categorical variables

Scaling numerical features

Splitting data into training & testing sets

Balancing the classes (if applicable)

Preparing the final dataset for ANN input

🤖 Model Architecture — Custom ANN

A custom Artificial Neural Network was built with TensorFlow.
The architecture includes:

Input layer

Dense hidden layers with activation functions


Output layer for binary classification



📈 Model Evaluation

Model performance is evaluated using:

Confusion Matrix

Accuracy Score

Precision

Recall

F1-Score

Loss & Accuracy Curves

These metrics help determine how well the ANN identifies churn customers.

🧩 Results Highlights

The ANN model successfully predicts churn patterns with good precision & recall

Visualizations help understand how variables affect churn

The evaluation metrics guide further improvement in hyperparameters or preprocessing

📁 Project Structure
├── Bank_Turnover.ipynb        # Main Jupyter Notebook
├── README.md                  # Project Documentation
├── data/                      # Dataset (not included for privacy)
└── models/                    # Saved models (optional)
