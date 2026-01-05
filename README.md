# MLflow Experiment Tracking with DAGsHub

This project demonstrates how to track machine learning experiments using **MLflow** integrated with **DAGsHub**.  
An **ElasticNet regression model** is trained on the Wine Quality dataset, and all parameters, metrics, and models are logged to a remote MLflow server hosted on DAGsHub.

## Setup & Run

### Clone the repository
git clone https://github.com/gobihanath2601/MLOps-dagshub-experiment-tracking-mlflow.git
cd MLOps-dagshub-experiment-tracking-mlflow

### Create and activate virtual environment
python -m venv venv
venv\Scripts\activate    # Windows
# source venv/bin/activate   # Linux / macOS

### Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

### Login to DAGsHub
dagshub login

### Run the training script (default parameters)
python main.py

### Run with custom parameters
python main.py 0.1 0.7
python main.py 0.01 0.9

Parameters:
- alpha: regularization strength
- l1_ratio: L1/L2 regularization balance

## MLflow Tracking

All experiments are logged to the DAGsHub MLflow server:


Logged items:
- Parameters (alpha, l1_ratio)
- Metrics (RMSE, MAE, R2)
- Trained models

## Screenshots

![DAGsHub MLflow UI](images/Capture5.PNG)
![MLflow Experiment Runs](images/Capture6.PNG)




