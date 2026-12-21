
# Phase 03 — Data Collection

## Project Information

- **Project ID:** ML-001
- **Project Name:** Intelligent Used Car Valuation System
- **Domain:** Machine Learning
- **Learning Type:** Supervised Learning
- **Problem Type:** Regression
- **Document Version:** 1.0.0

## 3.1 Data Source Identification

Multiple publicly available used vehicle datasets were identified
based on the predefined data requirements.

| Dataset | Source |
|---|---|
| Craigslist Used Cars | Kaggle |
| 100,000 UK Used Cars | Kaggle |
| Vehicle Sales Data | Kaggle |
| CarDekho Vehicle Dataset | Kaggle |

## 3.2 Dataset Assessment & Comparison

| Criteria | Craigslist | UK Used Cars | Vehicle Sales | CarDekho V3 |
|---|---|---|---|---|
| Reported Records | 426,880 | ~100,000 | 558,837 | 8,128 |
| Market | USA | UK | US Auction* | India |
| Price Type | Listing | Listing | Auction Selling | Listing |
| Complexity | High | Low | High | Moderate |

*Original auction data provenance requires further verification.

### Assessment Criteria

- Data volume
- Feature availability
- Target relevance
- Data quality
- Data recency
- Geographical consistency
- Data licensing
- Computational feasibility

The assessment is preliminary and based on published dataset
information.

## 3.3 Dataset Selection

The Craigslist Used Cars Dataset was selected as the primary
dataset for the project.

### Selection Justification

- Sufficient data volume
- Diverse vehicle manufacturers and models
- Relevant numerical and categorical features
- Real-world data quality challenges
- Suitability for advanced regression techniques
- Suitability for end-to-end machine learning development

### Known Limitations

- Historical pricing information
- Listing prices rather than actual transaction prices
- Potential missing values, duplicates, and outliers
- Limited geographical applicability
- Potentially sensitive information in raw records

The system will estimate used vehicle listing prices within
the supported US market and historical data context.

## 3.4 Data Acquisition

| Property | Details |
|---|---|
| Dataset Name | Used Cars Dataset |
| Publisher | Austin Reese |
| Hosting Platform | Kaggle |
| Original Source | Craigslist |
| Acquisition Method | Manual Download |
| Dataset Version | Version 11 |
| Acquisition Date | 2026-12-22 |
| File Format | CSV |
| Original Filename | vehicles.csv |
| File Size | 1.16 GB (1,163,344,787 bytes) |
| Reported Records | 426,880 |
| Reported Columns | 26 |
| Market | United States |
| Currency | USD |
| Target Variable | price |
| Price Type | Listing Price |
| Declared License | CC0: Public Domain |

Exact dataset dimensions and data quality will be verified
during the Data Understanding phase.

## 3.5 Raw Data Storage

The original dataset is stored in:

`data/raw/vehicles.csv`

### Data Directory Structure

    data/
    ├── raw/
    │   ├── vehicles.csv
    │   └── vehicles.csv.dvc
    ├── interim/
    └── processed/

| Directory | Purpose |
|---|---|
| raw | Original and unmodified datasets |
| interim | Intermediate data transformations |
| processed | Datasets prepared for machine learning |

### Storage Guidelines

- Preserve the original raw dataset.
- Do not overwrite raw data during preprocessing.
- Store intermediate and processed datasets separately.
- Exclude large dataset files from Git tracking.
- Avoid exposing sensitive information from raw records.

## 3.6 Dataset Versioning

Dataset versioning is implemented using DVC
(Data Version Control).

| Property | Details |
|---|---|
| Versioning Tool | DVC |
| DVC Version | 3.67.1 |
| Tracked Dataset | data/raw/vehicles.csv |
| Metadata File | data/raw/vehicles.csv.dvc |
| Version Identifier | Content hash recorded in the DVC metadata file |
| Storage | Local DVC Cache |
| Remote Storage | Not Configured |
| Version Control | Git and GitHub |
| Tracking Status | Verified |

### Versioning Strategy

- Track the original dataset using DVC.
- Maintain dataset version identifiers through DVC metadata.
- Track DVC configuration and metadata files using Git.
- Exclude large dataset files and the DVC cache from Git.
- Preserve dataset integrity and support reproducibility.

### Verification

Dataset tracking was verified using:

    dvc status data/raw/vehicles.csv.dvc
    dvc status

Both commands confirmed that the tracked data was up to date.

Remote DVC storage remains a future implementation task.
The current local cache is not an independent remote backup.

## 3.7 Data Collection Documentation

Data sources, assessment criteria, selection decisions,
acquisition metadata, storage configuration, and dataset
versioning details have been documented for reproducibility
and future reference.

### Dataset References

- [Craigslist Used Cars Dataset](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data)
- [100,000 UK Used Cars Dataset](https://www.kaggle.com/datasets/adityadesai13/used-car-dataset-ford-and-mercedes)
- [Vehicle Sales Dataset](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data)
- [CarDekho Vehicle Dataset](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)

## Phase Status

- [x] Data Source Identification
- [x] Dataset Assessment & Comparison
- [x] Dataset Selection
- [x] Data Acquisition
- [x] Raw Data Storage
- [x] Dataset Versioning (Local)
- [x] Data Collection Documentation

**Status:** Phase 03 Completed

**Next Phase:** Phase 04 — Data Understanding
