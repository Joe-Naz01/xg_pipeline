# XGBoost Pipelines & Preprocessing 

This repository showcases the implementation of scikit-learn `Pipeline` objects combined with `XGBoost`. The goal is to move from manual, fragmented data cleaning to a streamlined, automated pipeline that ensures consistent preprocessing for both training and inference.

## Project Overview
When working with raw data like the Ames Housing dataset, preprocessing is just as important as the model itself. This project integrates:
* **Feature Imputation**: Using `SimpleImputer` to handle missing values automatically.
* **Categorical Encoding**: Handling non-numeric features through standardized transformation steps.
* **XGBoost Integration**: Piping clean, processed data directly into an `XGBRegressor`.

## Key Features
* **Pipeline Orchestration**: Wrapping preprocessing steps and model training into a single `Pipeline` object to ensure the model remains portable and reproducible.
* **Data Leakage Prevention**: Using pipelines to ensure transformations (like mean/median imputation) are fit only on training data and applied consistently to the test set.
* **Automatic Workflow**: Reducing manual intervention by automating the journey from raw CSV to a trained, predictive model.
* **Exploratory Analysis**: Basic investigation of the unprocessed Ames housing data to understand the underlying distribution before fitting the model.



## 🛠️ Tech Stack
* **Language**: Python
* **Machine Learning**: `xgboost`, `scikit-learn` (Pipelines, Imputers)
* **Data Handling**: `pandas`, `numpy`

## Setup & Installation

### 1. Environment Configuration
It is recommended to use a Conda or virtual environment:

```bash
# Create and activate the environment
git clone https://github.com/Joe-Naz01/xg_pipeline.git
cd xg_pipeline
jupyter notebook

conda create -n xgboost_pipeline python=3.10 -y
conda activate xgboost_pipeline

# Install dependencies
pip install -r requirements.txt