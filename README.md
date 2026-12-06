# Anomaly Detection for Data Quality

A Python-based project exploring how machine learning techniques can identify anomalies and improve data accuracy using the California Housing dataset.

## Overview

This project implements and compares two unsupervised machine learning algorithms, Isolation Forest and Local Outlier Factor (LOF), alongside a statistical Interquartile Range (IQR) baseline to identify anomalous records in a dataset containing approximately 20,000 records.

## Methodology

- Data profiling, preprocessing, and cleaning.
- Injection of synthetic anomalies to establish labelled evaluation data.
- Implementation of Isolation Forest and Local Outlier Factor.
- Comparison against a statistical IQR baseline.
- Evaluation using precision, recall, and F1-score.
- Analysis of the impact of anomaly detection on downstream prediction accuracy.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab

## Objective

Evaluate the effectiveness of different anomaly detection techniques and examine how identifying and handling anomalous data can improve overall data quality and the reliability of predictive models.
