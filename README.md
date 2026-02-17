# Task-4-AI-ML
Task 4 – Logistic Regression: Threshold Tuning & Sigmoid Function
Objective

To train a Logistic Regression model, optimize the classification threshold using F1-score, and understand the working of the sigmoid function.

Dataset Preparation
Split the dataset into training and testing sets.
Standardized features using StandardScaler to ensure equal feature scaling.

Model Training
Applied Logistic Regression on the scaled training data.
Used predict_proba() to obtain probability scores for the positive class.

Threshold Tuning
By default, Logistic Regression uses a threshold of 0.5 to classify outputs.
In this task:

Generated threshold values from 0 to 1.
Computed F1-score for each threshold.
Selected the threshold that produced the maximum F1-score.
Re-evaluated the model using the optimal threshold.
Plotted Threshold vs F1-score graph for visualization.
This helped in improving the balance between Precision and Recall.
Sigmoid Function Explanation

Logistic Regression uses the Sigmoid Function:
σ(z)=1/1+e−z​
​Where:
𝑧=𝑤𝑋+𝑏
w = weights
X = features
b = bias

Why Sigmoid is Used:
Converts linear output into probability (range 0–1)
Produces an S-shaped curve
Enables classification based on a chosen threshold
