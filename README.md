# Urban Waste Generation Prediction - India

A machine-learning project for predicting daily municipal waste generation across Indian cities. The project prepares a waste-management dataset, encodes categorical features, compares ensemble regression models, and evaluates predictions using temporal train/test splits.

## Project Overview

The source dataset contains city-level waste-management observations from 2015 to 2026, including population, urbanization, waste collection, recycling, landfill, environmental, and infrastructure attributes.

The target variable is:

- `Daily_Waste_Generation_Tons`

The workflow is implemented in Jupyter notebooks:

1. Clean and feature-engineer the raw dataset.
2. Convert categorical variables into numerical features.
3. Split observations chronologically for model evaluation.
4. Train Random Forest and XGBoost regressors.
5. Compare model performance with R-squared, RMSE, and MAE.

## Repository Contents

| File                                | Description                                                  |
| ----------------------------------- | ------------------------------------------------------------ |
| `Waste_Management_India_20K.csv`  | Raw dataset with 25,203 records and 42 columns               |
| `feature_engineering.ipynb`       | Data cleaning, categorical encoding, and feature preparation |
| `FE_Waste_Management_India.csv`   | Engineered dataset with 25,203 records and 33 columns        |
| `train_randomF.ipynb`             | Random Forest regression model                               |
| `train_xgb.ipynb`                 | XGBoost regression model                                     |
| `Problem Statement.pdf`           | Original project problem statement                           |
| `Resource Gathering Report.pdf`   | Data and resource gathering report                           |
| `Model Implementation Report.pdf` | Model implementation report                                  |

## Dataset

`Waste_Management_India_20K.csv` combines demographic, geographic, environmental, and waste-management variables, including:

- City, state, region, and city category
- Year, month, season, population, and population density
- Waste type and treatment method
- Collection efficiency and waste segregation rate
- Recycling, composting, and landfill dependence
- Smart bins, collection vehicles, worker count, and municipal budget
- Air quality, rainfall, tourism, and industrial activity

The engineered dataset is created by:

- Removing identifier and derived target-adjacent columns
- Applying one-hot encoding to categorical columns
- Exporting the final dataset to `FE_Waste_Management_India.csv`

## Model Training

Both model notebooks use a chronological split:

- **Training:** Years 2015-2022
- **Testing:** Years after 2022

The target column is excluded from the feature matrix.

### Random Forest

```python
RandomForestRegressor(
    n_estimators=200,
    max_depth=10,
    min_samples_split=5,
    random_state=42,
    n_jobs=-1
)
```

### XGBoost

```python
XGBRegressor(
    n_estimators=200,
    max_depth=6,
    learning_rate=0.1,
    random_state=42
)
```

## Results

| Model         | R-squared | RMSE (tons) | MAE (tons) |
| ------------- | --------: | ----------: | ---------: |
| Random Forest |     0.988 |      65.213 |     20.801 |
| XGBoost       |     0.983 |      77.412 |     22.887 |

In the recorded runs, Random Forest achieved the better test-set performance.

## Setup

### 1. Create and activate a virtual environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
python -m pip install pandas numpy matplotlib scikit-learn xgboost jupyter
```

### 3. Run the notebooks

Open the notebooks from the project directory:

```powershell
jupyter notebook
```

Run them in this order:

1. `feature_engineering.ipynb`
2. `train_randomF.ipynb`
3. `train_xgb.ipynb`

Keep the CSV and notebook filenames in the project directory because the notebooks load datasets using relative filenames.
