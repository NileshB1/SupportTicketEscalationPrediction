# Support Ticket Escalation Prediction (Phase I)

This repository holds a Python-based machine learning pipeline for predicting whether customer support tickets will be escalated. It includes data preparation, feature engineering, exploratory analysis, and baseline model training.

## Project Structure

- `.env/` (To be deleted)
  - Python virtual environment used by this repository.
- `escalation_prediction/`
  - Main project folder containing the source code, data, and model artifacts.
- `escalation_prediction/src/`
  - Python modules for data loading, preprocessing, EDA, and baseline training.
- `escalation_prediction/data/`
  - Datasets used by the project, including raw ticket data and processed files.
- `models/`
  - Saved baseline model artifacts.
- `results/`
  - Output reports, plots, and evaluation results.
- `mlruns/`
  - MLflow experiment artifacts and tracking logs.

## Key Files

- `escalation_prediction/src/baseline_models.py`
  - Trains baseline classifiers and logs evaluation metrics.
- `escalation_prediction/src/preprocessor.py`
  - Cleans text fields, handles missing values, and produces processed dataset files.
- `escalation_prediction/src/data_loader.py`
  - Contains dataset loading utilities for Hugging Face and Kaggle sources.
- `escalation_prediction/src/eda.py`
  - Generates exploratory analysis outputs.
- `escalation_prediction/requirements.txt`
  - Python dependencies required to run the project.

## Setup

1. Open a terminal in the repository root:

   ```powershell
   cd SupportTicketEscalationPrediction
   ```

2. Activate the existing virtual environment:

   ```powershell
   .\.env\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```powershell
   pip install -r escalation_prediction\requirements.txt
   ```

## Data Preparation

The pipeline expects a cleaned dataset at:

- `escalation_prediction/data/processed/cleaned_data.pkl`

If raw data is available under `escalation_prediction/data/raw/`, run the preprocessing module to produce the cleaned pickle file.

```powershell
python escalation_prediction\src\preprocessor.py (SupportTicketEscalationPrediction\escalation_prediction> python -m src.preprocessor))
```

## Running Baseline Models

To train the baseline classifiers and generate evaluation outputs:

```powershell
python escalation_prediction\src\baseline_models.py (SupportTicketEscalationPrediction\escalation_prediction> python -m src.baseline_models)
```

This script will:

- Load the processed dataset
- Vectorize text using TF-IDF
- Add engineered text and sentiment features
- Train Logistic Regression, Random Forest, and XGBoost models
- Save model artifacts to `models/baseline/`
- Store evaluation figures and metrics in `results/`
- Log experiment data to `mlruns/`

## Exploratory Analysis

To create exploratory charts and summary statistics, run:

```powershell
python escalation_prediction\src\eda.py (SupportTicketEscalationPrediction\escalation_prediction> python -m src.eda)
```

## Notes

- The current training code includes feature engineering for text length, punctuation counts, keyword flags, and sentiment score.
- `mlruns/` contains MLflow experiment history; review this folder to inspect logged runs.
- If the data path changes, update the `data_path` value in `escalation_prediction/src/baseline_models.py` or provide a matching dataset file in the expected location.

## Recommended Workflow

1. Activate the environment.
2. Install dependencies.
3. Load datasets
4. If needed, preprocess raw ticket data.
5. Run EDA to verify dataset quality
6. Train baseline models and inspect results

## Contact

For follow-up work, focus on adding better text features, labeling quality checks, and model explainability.
