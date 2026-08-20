# Machine Learning-Based Network Intrusion Detection System

## Overview

This project implements a machine-learning-based Network Intrusion Detection System (NIDS) using the CIC-IDS2017 dataset. The system analyzes network traffic and classifies it as benign or malicious. It distinguishes between normal traffic, DDoS attacks, and PortScan attacks.

## Objectives

- Detect abnormal network traffic using machine-learning techniques.
- Classify traffic into BENIGN, DDoS, and PortScan categories.
- Evaluate model performance using precision, recall, F1-score, accuracy, and confusion matrices.
- Create reproducible datasets, trained models, reports, and visualizations.

## Technology Stack

- Python 3.11
- pandas
- NumPy
- scikit-learn
- Random Forest Classifier
- Matplotlib
- CIC-IDS2017 dataset
- Git and GitHub

## Dataset

This project uses the CIC-IDS2017 network intrusion detection dataset. The experiments use benign traffic, DDoS traffic, and PortScan traffic.

The dataset was cleaned by removing missing values, infinite values, and duplicate records. The cleaned data was divided into training and testing datasets using a stratified 80/20 split.

## Project Structure

data/
  raw/
  processed/
models/
reports/
notebooks/
src/
tests/
requirements.txt
README.md

## Machine-Learning Models

Two Random Forest models were developed.

### Binary Classification Model

The first model classifies network traffic into two categories:

- BENIGN
- DDoS

The trained model is saved at:
models/random_forest.joblib

### Multiclass Classification Model

The improved model classifies network traffic into three categories:

- BENIGN
- DDoS
- PortScan

The trained model is saved at:
models/multiclass_random_forest.joblib

## Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

The project includes these evaluation files:

reports/multiclass_report.txt
reports/confusion_matrix.png
reports/multiclass_confusion_matrix.png
reports/feature_importance.png

The confusion matrices show the number of correctly and incorrectly classified traffic records. The feature-importance chart shows which network-flow features contributed most to the Random Forest model's predictions.

## How to Run

Create a Python virtual environment:
python -m venv venv

Activate the environment on Windows:
venv\Scripts\activate

Install the required packages:
venv\Scripts\python.exe -m pip install -r requirements.txt

Prepare the CIC-IDS2017 dataset and place the required CSV files inside the data/raw folder. Cleaned, training, and testing files should be stored inside the data/processed folder.

The trained models are stored in the models folder. Evaluation reports and visualizations are stored in the reports folder.

## Limitations

The models were evaluated using benchmark network-traffic data. Their performance may not be identical on live network traffic because real networks can contain different traffic patterns, devices, protocols, and attack techniques.

This project is intended for educational purposes and authorized defensive-security research only. It must not be used to monitor or attack networks without explicit permission.

## Future Improvements

- Add a FastAPI prediction service.
- Build a Streamlit dashboard for interactive alerts.
- Add more attack categories.
- Test the models on additional intrusion-detection datasets.
- Add model explainability using SHAP.
- Add real-time traffic analysis in an authorized laboratory environment.
- Add alert severity levels and prediction history.
- Package the application using Docker.

## Conclusion

This project demonstrates how machine learning can be applied to network intrusion detection. It includes data preparation, cleaning, binary classification, multiclass classification, model evaluation, confusion-matrix analysis, and feature-importance analysis.

## Author

Your Full Name

Mohammed Faizan Raza

