## Description
This repository contains a machine learning project focused on human activity recognition based on smartphone accelerometer data.

The goal of the task is to classify human activities such as:
- walking
- running
- standing (idle)
- climbing stairs

Two machine learning models - **Support Vector Machine (SVM)** and **Random Forest** - are trained and compared using different evaluation metrics.

## Technologies
- **Python**
- **NumPy**
- **Pandas**
- **scikit-learn**
- **Jupyter Notebook**

## Functionality
- Loading and preprocessing accelerometer time-series data
- Automatic extraction of time-domain features:
  - mean
  - standard deviation
  - minimum
  - maximum
  - median
- Building a unified feature dataset from raw sensor signals
- Splitting data into training and test sets with stratification
- Training and evaluating machine learning models:
  - **Support Vector Machine**
  - **Random Forest Classifier**
- Model evaluation using classification_report:
  - precision
  - recall
  - F1-score
  - macro and weighted averages
- Comparison of model performance across all activity classes
- Analysis of model behavior on imbalanced classes

The comparison shows that Random Forest achieves more stable results on underrepresented classes, while SVM performs slightly worse for rare activities.

## Links
- **GitHub Repository:**  
  https://github.com/OAtamanchuk/goit-ds-hw-08
