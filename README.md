# Intelligent Used Car Valuation System

## Project Information

- **Project ID:** ML-001
- **Domain:** Machine Learning
- **Learning Type:** Supervised Learning
- **Problem Type:** Regression
- **Approach:** End-to-End ML Solution
- **Status:** Under Development

## Project Overview

An end-to-end machine learning system designed to
estimate used car prices based on vehicle specifications
and historical pricing data.

The project aims to implement the complete machine
learning lifecycle, from data collection and preprocessing
to model deployment, monitoring, and maintenance.

## Project Objectives

- Develop a reliable used car price prediction model.
- Compare multiple regression algorithms.
- Optimize model performance using hyperparameter tuning.
- Implement Explainable AI for model predictions.
- Track experiments and model performance.
- Develop a complete ML-powered web application.
- Implement MLOps and cloud deployment practices.

## Planned Features

- Used car price prediction
- Estimated price range
- Model explainability
- Model comparison and evaluation
- Experiment tracking
- Prediction history
- REST API
- Interactive web application
- Model monitoring and retraining

## Technology Stack

### Current Technologies

- Python 3.12
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels
- Jupyter Notebook
- Git
- DVC

### Planned Technologies

- XGBoost
- LightGBM
- CatBoost
- SHAP
- LIME
- Optuna
- MLflow
- FastAPI
- PostgreSQL
- Streamlit
- Pytest
- Docker
- GitHub Actions
- Microsoft Azure


## Project Structure

```text
project/
├── .dvc/
├── data/
│   ├── raw/
│   │   ├── vehicles.csv          # Local dataset (Git ignored)
│   │   └── vehicles.csv.dvc      # DVC metadata
│   ├── interim/
│   └── processed/
├── notebooks/
├── src/
├── models/
├── configs/
├── tests/
├── reports/
│   └── figures/
├── docs/
├── .dvcignore
├── .gitignore
├── requirements.txt
└── README.md
```

## Project Documentation

- [Phase 01 — Problem Definition & Business Understanding](docs01_problem_definition_and_business_understanding.md)
- [Phase 02 — Requirement Analysis](docs/02_requirement_analysis.md)
- [Phase 03 — Data Collection](docs/03_data_collection.md)

## Environment Setup (Windows)

Create a virtual environment:

```powershell
py -3.12 -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install project dependencies:

```powershell
python -m pip install -r requirements.txt
```

## Dataset

- **Dataset:** Craigslist Used Cars Dataset
- **Market:** United States
- **Target Variable:** Price (USD)
- **Data Versioning:** DVC

[Dataset Source](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)

## Model Performance

Model training and evaluation are pending.

## Project Development Status

- [x] Development environment setup
- [x] Problem definition and business understanding
- [x] Requirement analysis
- [x] Data collection
- [ ] Data understanding
- [ ] Exploratory data analysis
- [ ] Data preprocessing
- [ ] Feature engineering and selection
- [ ] Model training
- [ ] Model evaluation and comparison
- [ ] Hyperparameter tuning
- [ ] Experiment tracking
- [ ] Explainable AI
- [ ] ML pipeline development
- [ ] Application development
- [ ] Software testing
- [ ] Cloud deployment
- [ ] Model monitoring

## Project Status

This project is currently under active development.