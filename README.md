# Advertising Sales Prediction using Artificial Neural Network (ANN)

## Project Overview

This project uses an Artificial Neural Network (ANN) built with TensorFlow and Keras to predict product sales based on advertising budgets spent on TV, Radio, and Newspaper campaigns.
The objective is to learn the relationship between advertising expenditure and sales performance using deep learning techniques.

## Dataset

Features:
- TV Advertising Budget
- Radio Advertising Budget
- Newspaper Advertising Budget

Target:
- Sales

## Data Preprocessing

- Removed unnecessary columns
- Checked for missing values
- Performed correlation analysis
- Split data into training and testing sets
- Applied StandardScaler for feature scaling

## ANN Architecture

Input Layer: 3 Features
↓
Dense Layer (4 Neurons, ReLU)
↓
Output Layer (1 Neuron, Linear)

## Training Configuration

Optimizer: SGD

Loss Function: Mean Squared Error (MSE)

Callback: Early Stopping

Maximum Epochs: 10000

## Results

Model trained on 140 samples, tested on 60 samples (70-30 split)
The ANN model demonstrated strong predictive performance on the test dataset.

### Evaluation Metrics

| Metric | Value |
|----------|----------|
| Mean Absolute Error (MAE) | 0.887 |
| Mean Squared Error (MSE) | 1.197 |
| Root Mean Squared Error (RMSE) | 1.094 |
| R² Score | 0.952 |

### Performance Summary

- The model achieved an **R² Score of 0.952**, indicating that it explains approximately **95.2% of the variance in sales**.
- The **MAE of 0.887** shows that predictions deviate from actual sales values by less than one unit on average.
- The **RMSE of 1.094** indicates a low prediction error, demonstrating good model accuracy.
- Early Stopping was applied during training to reduce the risk of overfitting and improve generalization.
