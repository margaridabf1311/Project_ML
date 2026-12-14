# Everything & Then Some — Predicting 90-Day Repeat Purchases

**Machine Learning | Academic Year 2026/2027 | Group 24**

**Team:** António Mourisca · Margarida Ferreira · Marta Sêco  
**Repository:** [Project_ML](https://github.com/margaridabf1311/Project_ML)

## Project Overview

Everything & Then Some, Ltd. is a diversified wholesale company supplying businesses and specialist retailers across several product categories. Customer purchasing frequency varies considerably, making it useful to anticipate whether a customer is likely to return in the near future.

This project addresses the following business question:

> **Will a customer make another purchase within 90 days after the current transaction?**

The task is formulated as **binary classification**, using the target `repeat_purchase_90d`:

- **1:** The customer makes another purchase within the next 90 days.
- **0:** The customer does not make another purchase within that period.

The workflow covers business understanding, exploratory data analysis (EDA), data cleaning, feature engineering, model selection and evaluation, additional investigations, and deployment. The resulting predictions may support more targeted customer engagement and retention decisions.

## Data

The input files are located in `data/`:

| File | Purpose |
| --- | --- |
| `train.csv` | Labeled transactions used for model development and evaluation (6,534 observations). |
| `test.csv` | Unseen transactions for which predictions must be generated (986 observations). |
| `clientes.csv` | Additional customer-level attributes (1,143 customer records). |
| `sample_submission.csv` | Required Kaggle submission template, including the transaction identifiers. |

The target column is present in the training data but not in `test.csv`. Predictions are associated with transactions using the `ID` column.

## Repository Structure

```text
Project_ML/
├── data/
│   ├── train.csv
│   ├── test.csv
│   ├── clientes.csv
│   ├── sample_submission.csv
├── notebooks/
│   ├── 00_overview.ipynb
│   ├── 01_eda.ipynb
│   ├── 02_pipeline.ipynb
│   └── results/
│       └── ML_Group24_Final.csv
├── README.md
└── requirements.txt
```

This layout describes the intended final deliverable. The generated `results/` directory and final CSV must be included in the repository or created when running deployment. Experimental notebooks, backups, and alternative submissions are not part of the final deliverable.

## Setup

**Recommended:** use a dedicated Python environment and open the project in Visual Studio Code (with the Python and Jupyter extensions) or JupyterLab.

Clone the repository:

```bash
git clone https://github.com/margaridabf1311/Project_ML.git
cd Project_ML
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```bash
source .venv/bin/activate
```

Install the libraries imported by the notebooks:

```bash
python -m pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter ipykernel
```

These are the libraries identified in the supplied notebooks; exact package versions have not yet been pinned or independently verified in a clean environment. If the team adds a validated `requirements.txt`, replace the command above with `python -m pip install -r requirements.txt`.

## How to Run

**Important:** notebook paths such as `../data/train.csv` and `results/ML_Group24_Final.csv` are relative to the `notebooks/` directory. Run the notebooks with **`notebooks/` as the working directory** and preserve the directory structure above.

1. **`00_overview.ipynb` — Business Understanding.** Read the business context, prediction objective, assessment approach, and group contributions.
2. **`01_eda.ipynb` — Exploratory Data Analysis.** Review the raw data, target distribution, missing values, invalid values, customer characteristics, and temporal patterns that inform preprocessing.
3. **`02_pipeline.ipynb` — Data Cleaning, Classification, Additional Analyses, and Deployment.** Execute its cells from top to bottom in a fresh kernel. It contains the reusable cleaning functions, feature engineering, preprocessing and feature-selection pipelines, model comparison and tuning, evaluation, and submission generation.

Before running the deployment export, ensure the output folder exists. From the project root:

```bash
mkdir -p notebooks/results
```

On Windows PowerShell, the equivalent is:

```powershell
New-Item -ItemType Directory -Force notebooks/results
```

For a reproducibility check, restart the notebook kernel and run all cells in sequence. **A complete clean-environment execution should be verified before the final hand-in.** Running the main notebook may regenerate the submission CSV, so preserve any previously submitted version before rerunning it.

## Methodology

### Data Preparation

Cleaning rules are informed by the EDA. They address invalid negative values and extreme placeholders in selected historical variables, reconstruct inconsistent historical mean purchase values when sufficient information is available, introduce missingness indicators, parse transaction dates, and join selected customer attributes from `clientes.csv`.

Statistical preprocessing, including imputation, scaling, and categorical encoding, is performed inside the Scikit-Learn modelling pipeline so that fitted parameters are learned from training folds rather than validation folds.

### Feature Engineering and Model Assessment

The project develops transaction-level and customer-history predictors and investigates feature-selection alternatives. Seven classification algorithms are compared:

- Logistic Regression
- Gaussian Naive Bayes
- K-Nearest Neighbors (KNN)
- Decision Tree
- Multi-Layer Perceptron (MLP)
- Random Forest
- Gradient Boosting

The assessment uses **F1-score** as the primary model-selection metric and includes time-based cross-validation, hyperparameter tuning with `GridSearchCV`, nested cross-validation, and additional precision, recall and ranking metrics. The notebook also examines ensemble predictions and alternative decision thresholds.

Because the target concerns future purchases, the availability of historical target information and temporal boundaries remain important methodological considerations when interpreting validation results.

### Additional Investigations

The open-ended analyses investigate the consequences of validation design, feature selection/ablation, and where the final classifier performs less reliably, including calibration and subgroup behaviour.

## Final Model and Kaggle Deployment

In the supplied final model notebook, **Random Forest** is selected as the classification algorithm, with a **decision threshold of 0.46**.

Deployment starts from the original `test.csv` and `clientes.csv`, reapplies the cleaning and feature-engineering functions, constructs the customer-history predictors using available training information, and scores the unseen transactions using the fitted model.

The output is written to:

```text
notebooks/results/ML_Group24_Final.csv
```

The submission has the required two-column structure:

| Column | Description |
| --- | --- |
| `ID` | Original transaction identifier. |
| `repeat_purchase_90d` | Predicted class, either `0` or `1`. |

**Deployment validation in the supplied notebook:**

| Check | Result |
| --- | --- |
| Test observations | 986 |
| Missing prediction probabilities | 0 |
| Predicted repeat purchases (`1`) | 710 |
| Predicted non-repeat purchases (`0`) | 276 |
| Missing submission predictions | 0 |
| Submission shape | 986 rows × 2 columns |

The notebook checks identifier integrity, row preservation, feature availability, and binary prediction validity. These counts describe the **model's predictions**, not the unknown true outcomes of the test set. Kaggle leaderboard performance should be reported separately once the exact submitted file and score have been confirmed.


## Reproducibility and Limitations

- Preserve the original dataset names and relative directory structure.
- Execute the modelling notebook sequentially in a fresh kernel so that the fitted `best_pipeline`, selected `features`, and `FINAL_THRESHOLD` are available for deployment.
- Keep the raw datasets unchanged; rerunning the submission export may overwrite `ML_Group24_Final.csv`.
- Confirm that the final CSV committed to GitHub matches the selected Random Forest model and threshold of 0.46.
- The Kaggle test labels are unavailable locally, so deployment checks establish submission integrity rather than predictive accuracy on unseen targets.
- A validated, version-pinned dependency file and a complete fresh-environment run would strengthen reproducibility.

---

*Machine Learning 2026/2027 — Group 24.*

