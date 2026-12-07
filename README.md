# Anomaly Detection for Data Quality

A Python-based project comparing anomaly detection techniques and evaluating their impact on data quality and house price prediction accuracy using the California Housing dataset.

## Overview

This project implements and compares two unsupervised machine learning algorithms, Isolation Forest and Local Outlier Factor (LOF), alongside a statistical Interquartile Range (IQR) baseline using a dataset containing 20,640 records.

Three types of synthetic anomalies — lone, cluster, and near-normal — are introduced to evaluate the strengths and limitations of each detection method. A linear regression model is then used to assess the impact of removing detected anomalies on house price predictions.

## Methodology

- Data profiling, preprocessing, and cleaning.
- 80/20 training and testing split.
- Injection of three types of synthetic anomalies.
- Implementation of Isolation Forest, Local Outlier Factor, and IQR.
- Evaluation using precision, recall, and F1-score.
- House price prediction using linear regression before and after anomaly removal.
- Comparison of prediction performance using MAE, RMSE, and R².

## Key Findings

- Isolation Forest performed best at detecting lone and cluster anomalies.
- Local Outlier Factor performed best at detecting near-normal anomalies.
- Removing detected anomalies reduced mean absolute prediction error by 9.5% for lone anomalies, 7.5% for cluster anomalies, and 0.3% for near-normal anomalies.
- No single detection method performed best across all three anomaly types.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab

## Objective

Evaluate the effectiveness of different anomaly detection techniques and examine how identifying and removing anomalous records can improve data quality and predictive model performance.
