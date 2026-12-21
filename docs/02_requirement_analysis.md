# Phase 02 — Requirement Analysis

## Project Information

- **Project ID:** ML-001
- **Project Name:** Intelligent Used Car Valuation System
- **Domain:** Machine Learning
- **Learning Type:** Supervised Learning
- **Problem Type:** Regression
- **Document Version:** 1.0.0

## 2.1 Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| FR-001 | Vehicle Information Input | Accept vehicle specifications from users. |
| FR-002 | Input Validation | Validate required fields, data types, and supported input values. |
| FR-003 | Data Preprocessing | Preprocess input data consistently with the training pipeline. |
| FR-004 | Price Prediction | Generate an estimated used car price. |
| FR-005 | Prediction Interval | Provide an estimated price range. |
| FR-006 | Prediction Explainability | Explain feature-level contributions to predictions. |
| FR-007 | Prediction History | Store and retrieve previous prediction records. |
| FR-008 | REST API | Expose prediction functionality through REST API endpoints. |
| FR-009 | User Interface | Provide an interactive web interface. |
| FR-010 | Model Training | Support automated training of regression models. |
| FR-011 | Model Evaluation and Comparison | Evaluate and compare candidate models. |
| FR-012 | Experiment Tracking | Record hyperparameters, metrics, and artifacts. |
| FR-013 | Model Versioning | Maintain trained model versions. |
| FR-014 | Model Monitoring | Monitor data drift and prediction performance where ground truth is available. |
| FR-015 | Model Retraining | Support retraining when suitable new labeled data becomes available. |
| FR-016 | Error Handling | Return meaningful error messages for invalid inputs and failed requests. |

## 2.2 Non-Functional Requirements

| ID | Requirement | Description |
|---|---|---|
| NFR-001 | Performance | Provide predictions within an acceptable response time. |
| NFR-002 | Scalability | Support increasing prediction requests and data volumes. |
| NFR-003 | Reliability | Provide consistent results under identical inputs and model versions. |
| NFR-004 | Availability | Remain accessible during the defined operating period. |
| NFR-005 | Security | Protect sensitive information, credentials, and database connections. |
| NFR-006 | Data Privacy | Avoid unnecessary collection and exposure of personal information. |
| NFR-007 | Usability | Provide a simple and user-friendly interface. |
| NFR-008 | Maintainability | Maintain modular, readable, and documented source code. |
| NFR-009 | Reproducibility | Reproduce experiments using recorded data, configurations, and dependencies. |
| NFR-010 | Portability | Support compatible local and cloud environments. |
| NFR-011 | Testability | Support automated unit and integration testing. |
| NFR-012 | Observability | Maintain logs and relevant monitoring metrics. |
| NFR-013 | Robustness | Handle invalid inputs and unsupported data without unexpected failures. |
| NFR-014 | Resource Efficiency | Utilize computational resources efficiently. |
| NFR-015 | Extensibility | Support future models, features, and enhancements. |

### Proposed Measurable Targets

| Requirement | Target |
|---|---|
| Prediction API Latency | 95% of requests within 2 seconds under defined test load. |
| Critical Software Tests | 100% passing. |
| Reproducibility | Recorded dataset versions, configurations, dependencies, and random seeds. |
| Security | No exposed credentials in source code or Git history. |
| Input Validation | All defined invalid input test cases handled correctly. |

These targets are preliminary and will be refined
after infrastructure and system architecture assessment.

## 2.3 Data Requirements

| ID | Requirement | Description |
|---|---|---|
| DR-001 | Data Type | Structured tabular used vehicle data. |
| DR-002 | Target Variable | Numerical vehicle price. |
| DR-003 | Data Volume | Sufficient observations for reliable training and evaluation. |
| DR-004 | Feature Availability | Relevant vehicle specifications and pricing factors. |
| DR-005 | Data Quality | Defined completeness, consistency, and validity requirements. |
| DR-006 | Data Source | Reliable and identifiable data source. |
| DR-007 | Data Format | Machine-readable format, preferably CSV or Parquet. |
| DR-008 | Data Recency | Clearly identified and relevant market period. |
| DR-009 | Market Consistency | Consistent geographical market and currency. |
| DR-010 | Representativeness | Diverse vehicle brands, models, ages, and price segments. |
| DR-011 | Data Licensing | Compliance with applicable data usage permissions. |
| DR-012 | Data Privacy | Exclusion of unnecessary personally identifiable information. |
| DR-013 | Data Versioning | Documented and tracked dataset versions and modifications. |
| DR-014 | Leakage Prevention | Exclusion of features unavailable at prediction time. |
| DR-015 | Data Storage | Separate raw, interim, and processed datasets. |

### Proposed Dataset Specifications

| Specification | Requirement |
|---|---|
| Data Structure | Structured Tabular Data |
| Data Labeling | Labeled Dataset |
| Preferred Format | CSV or Parquet |
| Preferred Dataset Size | 10,000+ records |
| Feature Types | Numerical and Categorical |
| Target Type | Continuous Numerical |
| Geographical Coverage | Single Market |
| Target Currency | To be determined |
| Price Type | Actual transaction price preferred; listing price acceptable |

The preferred dataset size is a selection guideline,
not a mandatory minimum.

### Feature Requirements

| Feature | Priority |
|---|---|
| Price | Mandatory |
| Brand | High |
| Model | High |
| Manufacturing Year | High |
| Mileage | High |
| Fuel Type | High |
| Transmission | High |
| Engine Capacity | Desirable |
| Vehicle Condition | Desirable |
| Body Type | Desirable |
| Previous Owners | Desirable |
| Location | Desirable |
| Accident History | Desirable |
| Listing or Transaction Date | Desirable |

### Data Quality Dimensions

- Completeness
- Accuracy
- Consistency
- Validity
- Uniqueness
- Timeliness
- Representativeness

Raw datasets shall remain unchanged. Data-dependent
preprocessing shall be fitted only on training data
or cross-validation training folds.

## 2.4 Machine Learning Requirements

| ID | Requirement | Description |
|---|---|---|
| MLR-001 | Learning Type | Supervised machine learning for regression. |
| MLR-002 | Data Splitting | Appropriate splitting based on dataset characteristics. |
| MLR-003 | Preprocessing | Consistent and leakage-free preprocessing. |
| MLR-004 | Feature Engineering | Create and transform relevant features. |
| MLR-005 | Feature Selection | Apply appropriate techniques where beneficial. |
| MLR-006 | Baseline Models | Establish reference performance benchmarks. |
| MLR-007 | Model Training | Train and compare multiple suitable regression algorithms. |
| MLR-008 | Model Validation | Apply an appropriate cross-validation strategy. |
| MLR-009 | Model Evaluation | Evaluate models using MAE, RMSE, and R2. |
| MLR-010 | Hyperparameter Tuning | Optimize promising models. |
| MLR-011 | Generalization | Assess and address overfitting and underfitting. |
| MLR-012 | Error Analysis | Analyze prediction errors and residuals. |
| MLR-013 | Experiment Tracking | Record experiments using MLflow. |
| MLR-014 | Explainability | Explore SHAP and LIME for interpretation. |
| MLR-015 | Uncertainty Estimation | Provide calibrated prediction intervals. |
| MLR-016 | Model Selection | Select the final model based on validation and operational requirements. |
| MLR-017 | Final Testing | Evaluate the selected model on untouched test data. |
| MLR-018 | Model Persistence | Save trained models and preprocessing pipelines. |
| MLR-019 | Model Monitoring | Monitor data drift and prediction performance where suitable data is available. |
| MLR-020 | Model Retraining | Support retraining using suitable new labeled data. |

### Candidate ML Algorithms

| Category | Algorithms |
|---|---|
| Baseline | Dummy Regressor, Linear Regression |
| Regularized Regression | Ridge, Lasso, Elastic Net |
| Nonlinear Regression | Polynomial Regression, SVR, KNN |
| Tree-Based Regression | Decision Tree |
| Bagging | Random Forest, Extra Trees |
| Boosting | Gradient Boosting, XGBoost, LightGBM, CatBoost |
| Advanced Ensemble | Voting, Stacking |

### Proposed ML Configuration

| Component | Selection |
|---|---|
| ML Task | Regression |
| Training Approach | Multiple model comparison |
| Baseline | Dummy Regressor and Linear Regression |
| Splitting Strategy | Dataset-dependent |
| Validation Strategy | Dataset-dependent cross-validation |
| Primary Metric | MAE |
| Secondary Metrics | RMSE, R2 |
| Hyperparameter Tuning | GridSearchCV, RandomizedSearchCV, Optuna |
| Experiment Tracking | MLflow |
| Explainable AI | SHAP, LIME |
| Uncertainty Estimation | Conformal Prediction or Quantile Regression |
| Model Selection | Validation performance, explainability, and efficiency |
| Final Algorithm | To be determined experimentally |

Only relevant candidate algorithms and optimization
techniques will be selected for implementation.

## 2.5 System Requirements

| ID | Requirement | Description |
|---|---|---|
| SR-001 | Development Environment | VS Code and Jupyter Notebook. |
| SR-002 | Programming Environment | Python 3.12 with an isolated virtual environment. |
| SR-003 | Dependency Management | Documented project dependencies and versions. |
| SR-004 | Computational Resources | Sufficient CPU, RAM, and storage. |
| SR-005 | Data Storage | Separate raw, interim, and processed data storage. |
| SR-006 | Database | Relational database for prediction history. |
| SR-007 | API Infrastructure | Backend service for model inference. |
| SR-008 | Model Storage | Stored and versioned model artifacts. |
| SR-009 | Version Control | Git and GitHub. |
| SR-010 | Containerization | Docker-compatible execution. |
| SR-011 | Cloud Infrastructure | Compatible cloud deployment environment. |
| SR-012 | Monitoring Infrastructure | Logging and model monitoring capabilities. |
| SR-013 | Network Connectivity | Internet access for dependencies and external services. |

### Proposed Hardware Requirements

| Component | Minimum Starting Configuration | Recommended |
|---|---|---|
| CPU | 4 cores | 8 cores |
| RAM | 8 GB | 16 GB or higher |
| Storage | 10 GB free | 30 GB free SSD |
| GPU | Not required initially | Optional |
| Operating System | Windows 10/11 or Linux | Windows 11 with WSL2 or Linux |

Hardware requirements are preliminary estimates
and depend on dataset size and model complexity.

## 2.6 Technology Stack Selection

| Category | Technology |
|---|---|
| Programming Language | Python 3.12 |
| Query Language | SQL |
| Development | VS Code |
| Experimentation | Jupyter Notebook, Google Colab |
| Numerical Computing | NumPy |
| Data Manipulation | Pandas |
| Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy, Statsmodels |
| Machine Learning | Scikit-learn |
| Advanced ML | XGBoost, LightGBM, CatBoost |
| Hyperparameter Tuning | Optuna, Scikit-learn |
| Explainable AI | SHAP, LIME |
| Experiment Tracking | MLflow |
| Model Registry | MLflow Model Registry |
| Data Versioning | DVC |
| Model Serialization | Joblib / Model-native formats |
| Workflow Orchestration | Apache Airflow (if required) |
| Backend | FastAPI |
| Input Validation | Pydantic |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Frontend | Streamlit |
| Testing | Pytest |
| Logging | Python Logging |
| Containerization | Docker |
| Version Control | Git |
| Repository Hosting | GitHub |
| CI/CD | GitHub Actions |
| Cloud Platform | Microsoft Azure |
| Model Monitoring | Evidently AI |
| Configuration | YAML |
| Documentation | Markdown |

The proposed technology stack will be implemented
incrementally. Optional technologies will be used
only when justified by project requirements.

## 2.7 Constraints & Dependencies

### Project Constraints

| ID | Constraint | Description |
|---|---|---|
| CON-001 | Data Availability | Available datasets may not contain all desired vehicle features. |
| CON-002 | Data Quality | Performance depends on historical data quality and reliability. |
| CON-003 | Geographical Coverage | Initial system supports a single market. |
| CON-004 | Data Recency | Historical data may not represent current market conditions. |
| CON-005 | Price Availability | Listing prices may be used if transaction prices are unavailable. |
| CON-006 | Computational Resources | Training operates within available computational resources. |
| CON-007 | Budget | Development and deployment remain within the approved budget. |
| CON-008 | Compatibility | Technologies must be compatible with the project environment. |
| CON-009 | Data Licensing | Dataset usage and redistribution comply with licensing permissions. |
| CON-010 | Prediction Limitations | Estimated prices are not guaranteed selling prices. |
| CON-011 | Model Retraining | Retraining depends on suitable new labeled data. |

### Project Dependencies

| ID | Dependency | Description |
|---|---|---|
| DEP-001 | Dataset | Reliable labeled used car dataset. |
| DEP-002 | Python Environment | Compatible Python 3.12 environment. |
| DEP-003 | ML Libraries | Compatible preprocessing, training, and evaluation libraries. |
| DEP-004 | Database | PostgreSQL. |
| DEP-005 | Experiment Tracking | MLflow. |
| DEP-006 | Version Control | Git and GitHub. |
| DEP-007 | Cloud Infrastructure | Suitable Microsoft Azure services. |
| DEP-008 | Internet Connectivity | Access to external services and packages. |
| DEP-009 | Containerization | Docker-compatible infrastructure. |
| DEP-010 | Monitoring Data | Production inputs and actual outcomes where available. |

### Risk Assessment and Mitigation

| Risk | Mitigation Strategy |
|---|---|
| Insufficient Data | Evaluate alternative datasets. |
| Missing Important Features | Assess impact and revise input requirements. |
| Overfitting | Cross-validation and regularization. |
| Data Leakage | Leakage-free splitting and preprocessing. |
| Poor Model Performance | Error analysis, feature engineering, and optimization. |
| Outdated Pricing Data | Document supported market period and retrain when possible. |
| Data Drift | Implement drift detection and monitoring. |
| Compatibility Issues | Dependency versioning and virtual environments. |
| High Cloud Costs | Use resource-efficient infrastructure within the approved budget. |
| Unavailable Ground Truth | Monitor input drift separately from prediction accuracy. |

## Phase Status

- [x] Functional Requirements
- [x] Non-Functional Requirements
- [x] Data Requirements
- [x] Machine Learning Requirements
- [x] System Requirements
- [x] Technology Stack Selection
- [x] Constraints & Dependencies

**Status:** Phase 02 Requirements Defined

**Next Phase:** Phase 03 — Data Collection