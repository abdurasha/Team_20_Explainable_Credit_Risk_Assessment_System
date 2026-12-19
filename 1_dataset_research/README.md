# Explainable Credit Risk Assessment System — Part 1: Dataset Research

**Author:** Amin Ashirov  
**Student ID:** U2310035

## Overview

This is the dataset research and audit stage of an explainable credit risk assessment project using the LendingClub accepted-loans dataset (2007–2018Q4). It examines the structure, quality, missing values, target, data leakage, available features, and temporal distribution before preprocessing or model training.

## Included files

- `notebooks/01_dataset_research.ipynb` — dataset validation, structure, memory estimates, loading, and overview
- `notebooks/environment_check.ipynb` — Python environment check
- `DATASET_AUDIT.md` — full dataset audit report
- `audit_summary.json`, `dataset_column_inventory.csv`, `loan_status_distribution.csv` — recorded audit results
- `audit_work/` — supplied audit scripts and the missingness-by-year table
- `docs/data.md` — data source and placement
- `1_dataset_research.md` — part manifest

## Setup and run

Use a local Python 3.12 environment. From the repository root:

```bash
python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

Open `notebooks/environment_check.ipynb` and select the project environment.

Obtain `accepted_2007_to_2018Q4.csv` from an authorized LendingClub data source or public mirror and place it at `data/raw/accepted_2007_to_2018Q4.csv`. See [data documentation](docs/data.md). The large dataset is intentionally ignored by Git. Then open `notebooks/01_dataset_research.ipynb` and run it from top to bottom. The original aggregate notebook results are retained; individual loan previews and machine-specific path outputs are not published.

## Scope and limitations

This snapshot is Part 1 only. It includes the supplied audit report and aggregate results, but not the raw dataset or every intermediate artifact mentioned by the original report. For example, `pass2_analysis.py`, `pass2_results.json`, `status_by_issue_year.csv`, `maturity_by_year_term.csv`, and `univariate_auc_screen.csv` were not supplied. The corresponding helper scripts require those files. Later preprocessing, training, tests, and the demo app are outside this snapshot. The study does not provide a production credit decision system.

## Dataset attribution

LendingClub accepted-loan data, 2007–2018Q4. LendingClub and the associated data dictionary are the source of the dataset and field definitions. The raw data is not redistributed here.
