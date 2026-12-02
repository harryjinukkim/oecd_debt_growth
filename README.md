# OECD Debt and Economic Growth

An empirical Jupyter workflow studying the relationship between government debt, household debt, and subsequent GDP-per-capita growth across OECD countries. The notebooks construct 1-, 5-, and 9-year growth horizons starting in 2010 and estimate baseline and controlled regressions.

## Repository structure

- `jupyter/data_merge.ipynb`: combines Penn World Table 11.0 and IMF debt data and creates the analysis datasets.
- `jupyter/modelling.ipynb`: estimates OLS models with HC3 standard errors, compares specifications, and produces diagnostics and plots.
- `raw_data/`: `pwt110_data.xlsx` and `imf_debt_data.csv`.
- `modified_data/`: prepared datasets for the three growth horizons.
- `result/debt_growth_empirical_results.html`: saved regression output.

## Setup

Install Python 3 and Git LFS, then clone this repository with Git. From the repository root:

```bash
git lfs install
git lfs pull
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

`raw_data/imf_debt_data.csv` is stored with Git LFS because of its size. A plain source ZIP may contain an LFS pointer instead of the CSV; `git lfs pull` retrieves the actual data in a Git clone. The smaller Penn World Table workbook is included directly.

## Notebook workflow

1. Run `jupyter/data_merge.ipynb` to create `final_dataset_1.csv`, `final_dataset_5.csv`, and `final_dataset_9.csv`.
2. Run `jupyter/modelling.ipynb` to estimate the models and inspect regression tables, variance inflation factors, heteroskedasticity tests, partial regression plots, and residual plots.

The prepared datasets are included, so the modelling notebook can also run without rebuilding the merge. The notebooks resolve data paths from the repository root or the `jupyter/` directory. Run each notebook from top to bottom in its own kernel.

The controlled models include initial income, initial capital, human-capital growth, and capital growth. These regressions describe associations in the sample; the repository does not establish a causal identification strategy.
