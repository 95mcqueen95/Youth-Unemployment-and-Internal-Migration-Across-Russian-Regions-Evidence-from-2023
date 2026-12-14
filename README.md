# Youth unemployment and internal migration across Russian regions

**Evidence from 2023 · Stanislav Samotes · HSE**

Do regions with higher youth unemployment lose more young residents to other regions? This study compares 83 territorial units using interregional migration balances and unemployment rates for people aged 20–29.

**Main finding.** Across seven specifications, the 95% confidence interval for the unemployment coefficient includes zero. Higher regional wages are associated with higher net migration in all six equally weighted specifications. Giving more weight to regions with larger youth populations reduces the wage estimate and widens its interval to include zero.

## Run the analysis

You need [two CSV extracts and one Rosstat PDF](DATA.md). The repository contains code and documentation. The three inputs must be supplied separately. Start with notebook 01, which builds the dataset used independently by 02–04.

| Notebook | What it produces | Run |
|---|---|---|
| [01 Data Preparation](notebooks/01_data_preparation.ipynb) | Regional dataset, geographic crosswalk and data dictionary | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/95mcqueen95/Youth-Unemployment-and-Internal-Migration-Across-Russian-Regions-Evidence-from-2023/blob/main/notebooks/01_data_preparation.ipynb) |
| [02 Exploratory Analysis](notebooks/02_exploratory_analysis.ipynb) | Distributions, correlations and regional comparisons | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/95mcqueen95/Youth-Unemployment-and-Internal-Migration-Across-Russian-Regions-Evidence-from-2023/blob/main/notebooks/02_exploratory_analysis.ipynb) |
| [03 Regression Analysis](notebooks/03_regression_analysis.ipynb) | OLS estimates, standardized coefficients and confidence intervals | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/95mcqueen95/Youth-Unemployment-and-Internal-Migration-Across-Russian-Regions-Evidence-from-2023/blob/main/notebooks/03_regression_analysis.ipynb) |
| [04 Robustness Checks](notebooks/04_robustness_checks.ipynb) | Diagnostics, sensitivity checks and leave-one-out estimates | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/95mcqueen95/Youth-Unemployment-and-Internal-Migration-Across-Russian-Regions-Evidence-from-2023/blob/main/notebooks/04_robustness_checks.ipynb) |

### Google Colab

1. Open 01 and select **Runtime → Run all**. Allow Google Drive access.
2. Select all three inputs together when prompted. Colab saves them under `My Drive/HSE_PopDev_2023/data/raw/`. If you already ran 01, check that this folder contains exactly one matching copy of each file.
3. Check for **Verified 83 territories and 12 fields**. Run the other notebooks using the same Google account. Tables appear in `results/` and charts in `figures/` under the same project folder.

### Local installation

Use Python 3.12. From the repository root on macOS or Linux, copy the three inputs into `data/raw/` and run the following commands.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

On Windows, create the environment with `py -3.12 -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1` in PowerShell. Use the environment's Python kernel. Open the notebooks in numerical order, or execute all four from the repository root in Bash.

```bash
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=180 --output-dir=executed notebooks/*.ipynb
```

## Interpretation

The outcome is the number of interregional arrivals minus departures per 1,000 residents aged 20–29. A positive value indicates net inflow. Each territory receives equal weight in the primary models.

| Adjusted model, 83 territories | Difference per 1,000 | 95% HC3 interval |
|---|---:|---:|
| Youth unemployment, +1 percentage point | +0.180 | −0.060 to +0.419 |
| Monthly wage, +10,000 RUB | +2.259 | +1.239 to +3.279 |
| Urban population share, +1 percentage point | −0.188 | −0.386 to +0.010 |

Each row holds the other predictors constant. The unemployment-only model explains 1.2% of the observed regional variation. Including wages and urbanization raises that share to 29.5%. These regional comparisons cannot establish why individuals move.

Notebook 04 checks influential observations, alternative geographic samples, log wages, federal district effects and population weighting. With youth population weights, the estimated wage difference is +0.855 per 1,000 (95% interval −1.789 to +3.500). The weighted model emphasizes larger populations. A change in significance alone does not establish a difference between the two coefficients.

## What to check before using the estimates

The [data notes](DATA.md) document two unresolved issues. The territorial treatment assumes that parent oblasts include their autonomous districts in both extracts. The regional balances also sum to a nonzero residual after removing overlaps. Interpret the estimates subject to these limitations. HC3 standard errors allow for unequal error variance, while spatial dependence remains possible.

For the full set of estimates, see the locally generated `results/ols.csv` and `results/robustness_contrasts.csv`. The presentation table is available in `results/regression_table.html` and the sensitivity chart in `figures/robustness_contrasts.png`.
