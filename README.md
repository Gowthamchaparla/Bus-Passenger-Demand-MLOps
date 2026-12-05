# 🚌 Public Bus Passenger Demand Estimation using MLOps

## 📌 Project Overview

The **Public Bus Passenger Demand Estimation** project uses Machine Learning and MLOps techniques to predict the number of passengers travelling on public bus routes.

The system uses historical passenger demand, route information, time, day, and festival information to estimate passenger demand.

The project implements an end-to-end MLOps pipeline using **Prefect, MLflow, FastAPI, and GitHub Actions** to automate preprocessing, model training, evaluation, registration, prediction, and testing.

## 🎯 Objectives

- Predict passenger demand for public bus transportation.
- Develop and compare baseline and festival-aware ML models.
- Automate the ML workflow using Prefect.
- Track experiments and register models using MLflow.
- Deploy predictions through a FastAPI REST API.
- Implement automated testing and CI using GitHub Actions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas, NumPy | Data processing |
| Scikit-learn | Machine Learning |
| Random Forest Regressor | Passenger demand prediction |
| Prefect | Workflow orchestration |
| MLflow | Experiment tracking and model registry |
| FastAPI | Prediction API |
| Pytest | Automated testing |
| GitHub Actions | Continuous Integration |
| Joblib | Model serialization |

## 📂 Project Structure

```text
Bus-Passenger-Demand-MLOps/
│
├── data/
│   ├── raw/
│   │   ├── passengers_v1.csv
│   │   ├── passengers_v2.csv
│   │   ├── train_v1.csv
│   │   ├── train_v2.csv
│   │   └── common_test.csv
│   │
│   └── features/
│       ├── features_v1.csv
│       ├── features_v2.csv
│       └── common_test_features.csv
│
├── src/
│   ├── __init__.py
│   └── features.py
│
├── models/
│   ├── model_v1.pkl
│   ├── model_v2.pkl
│   └── production_model.pkl
│
├── api/
│   ├── __init__.py
│   └── main.py
│
├── tests/
│   └── test_api.py
│
├── workflows/
│
├── reports/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── requirements.txt
├── .gitignore
└── README.md
```

## 📊 Dataset Description

The project uses a synthetic bus passenger dataset containing routine and festival travel records.

**Dataset features:**

| Feature | Description |
|---|---|
| trip_id | Unique trip identifier |
| route | Bus route (R1, R2, R3, R4) |
| hour | Travel hour |
| day | Day of the week |
| historical_demand | Previous passenger demand |
| festival | Festival indicator |
| passengers | Actual passenger count (target) |

### Dataset Versions

- **V1:** Baseline dataset containing 320 routine records.
- **V2:** Extended dataset containing 460 records, including routine and festival demand.

### Data Split

| Dataset | Records |
|---|---:|
| V1 Training | 256 |
| V2 Training | 368 |
| Common Testing | 92 |

## ⚙️ Feature Engineering

The following features are generated:

- Route encoding
- Hour and day
- Historical passenger demand
- Festival indicator
- Peak-hour indicator
- Weekend indicator
- Hour sine transformation
- Hour cosine transformation

These features help the model capture route patterns, daily travel trends, and festival-related demand changes.

## 🤖 Machine Learning Models

Two Random Forest Regression models are developed.

**Model V1: Baseline Model**
-
