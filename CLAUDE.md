# CLAUDE.md - AI Assistant Guide for Macroeconomic Forecasting Project

## Project Overview

This repository contains an econometric time-series analysis project investigating whether inflation data can improve unemployment rate forecasts for the UK (GBR) and Germany (DEU) economies.

**Author:** Xiaoyang Ma
**GitHub:** https://github.com/Xiaoyang02-bot
**Project Type:** Academic research - Personal Python implementation
**Original Context:** This is a Python reimplementation of a Stata-based assignment from "Applied Econometrics II" at the University of Nottingham

### Research Question
Does incorporating lagged inflation data improve the accuracy of unemployment rate forecasts compared to purely autoregressive models?

### Methodology
1. Data preparation and exploratory analysis (time series plots, scatter plots, ACF/PACF)
2. In-sample model estimation and selection using AIC and Breusch-Godfrey tests
3. Out-of-sample forecasting (2016Q1-2019Q4)
4. Forecast evaluation using Mean Squared Error (MSE) and Mean Absolute Error (MAE)

## Repository Structure

```
.
├── README.md                                           # Project documentation
├── CLAUDE.md                                          # This file - AI assistant guide
├── Time-Series-Forecasting-UK-Germany-checkpoint.ipynb # Main analysis notebook
├── oecd_phillips_assignment.dta                       # OECD data in Stata format
└── Output/                                            # Generated outputs (created at runtime)
    ├── *.png                                          # Visualization plots
    └── *.csv                                          # Summary statistics and results
```

## Key Files

### Primary Analysis File
**`Time-Series-Forecasting-UK-Germany-checkpoint.ipynb`**
- Main Jupyter notebook containing all analysis code
- Sequential execution from top to bottom required
- Contains approximately 30+ code cells organized by analysis sections
- Generates all visualizations and statistical outputs

### Data File
**`oecd_phillips_assignment.dta`**
- Stata format (.dta) dataset
- Contains OECD macroeconomic data from 1946-2020
- Key variables:
  - `qdate`: Quarterly date index
  - `dunemp_GBR`, `dunemp_DEU`: Change in unemployment rates
  - `dinf_GBR`, `dinf_DEU`: Change in inflation rates
  - `quarter`: Seasonal indicator (1-4)
  - Multiple country variables (95 columns total)

### Output Directory
**`Output/`**
- Created automatically by the notebook on first run
- Contains generated PNG graphs and CSV summary tables
- Not tracked in git (should be in .gitignore)

## Development Environment

### Required Dependencies
```python
pandas              # Data manipulation and lagged variable creation
matplotlib          # All visualizations
statsmodels         # OLS regression, diagnostic tests, forecasting
scikit-learn        # Forecast accuracy metrics (MAE, MSE)
jupyter            # Notebook environment
```

### Installation
```bash
# Using pip
pip install pandas matplotlib statsmodels scikit-learn jupyter

# Using conda
conda install pandas matplotlib statsmodels scikit-learn jupyter
```

### Python Version
- Python 3.x (3.7+ recommended)
- No Python 2 compatibility

## Data Analysis Workflow

### Section 1: Data Loading and Preparation (Cells 1-2)
```python
# Key operations:
- Load .dta file using pd.read_stata()
- Convert qdate to datetime and set as index
- Create Output/ directory if it doesn't exist
```

### Section 2: Exploratory Analysis - Q1 (Cells 3-7)
```python
# Outputs:
- Summary statistics for both countries
- Time series plots (1980+ for UK, 1990+ for Germany)
- Scatter plots (unemployment vs inflation)
- ACF/PACF plots (24 lags) for serial correlation analysis
```

### Section 3: Germany (DEU) Model Estimation - Q2 (Cells 8-13)
```python
# Sample period: 1991Q2-2015Q4
# Models tested:
1. ARDL(2,2): 2 lags of unemployment + 2 lags of inflation
2. ARDL(2,3): 2 lags of unemployment + 3 lags of inflation
3. AR(2): 2 lags of unemployment only

# All models include:
- Seasonal dummy variables (Q2, Q3, Q4)
- Constant term
- Breusch-Godfrey test for serial correlation (4 lags)
- AIC for model comparison
```

### Section 4: Germany (DEU) Forecasting - Q3 (Cells 14-18)
```python
# Out-of-sample period: 2016Q1-2019Q4 (16 quarters)
# Generates:
- Point forecasts
- 90% confidence intervals
- Individual forecast plots for each model
- Combined comparison plot
```

### Section 5: Germany (DEU) Evaluation - Q4 (Cells 19-20)
```python
# Metrics:
- Mean Absolute Error (MAE) for all three models
- Results exported to CSV
```

### Section 6: UK (GBR) Analysis - Q2/Q3/Q4 (Cells 21-30)
```python
# Sample period: 1983Q2-2015Q4
# Models tested:
1. ARDL(1,3): 1 lag of unemployment + 3 lags of inflation
2. ARDL(2,3): 2 lags of unemployment + 3 lags of inflation
3. AR(4): 4 lags of unemployment only

# Same workflow as Germany section
# Evaluation metric: Mean Squared Error (MSE)
```

## Code Conventions and Patterns

### Variable Naming
- Suffixes indicate country: `_GBR` (UK), `_DEU` (Germany)
- Lag notation: `_L1`, `_L2`, `_L3`, `_L4` (Stata-style)
- Forecast outputs: `_hat1`, `_hat2`, `_hat3` (yhat notation)
- Confidence bounds: `_lb` (lower bound), `_ub` (upper bound)

### Data Handling
- **Critical**: All models must use the same sample size via `.dropna()`
- Lag creation uses `.shift(n)` method
- Time filtering uses string-based indexing: `df.loc['1991-04-01':'2015-12-31']`
- Seasonal dummies created with `pd.get_dummies()` with `dtype=int`

### Model Estimation Pattern
```python
# Standard workflow for each model:
1. Define Y (dependent variable)
2. Define X variables list
3. Add constant: X = sm.add_constant(df[X_vars])
4. Fit model: model = sm.OLS(Y, X).fit()
5. Extract AIC: model.aic
6. Run diagnostics: sm_diag.acorr_breusch_godfrey(model, nlags=4)
```

### Forecasting Pattern
```python
# Standard workflow:
1. Prepare out-of-sample X data with same variables
2. Get predictions: forecast_results = model.get_prediction(X_oos)
3. Extract summary: forecast_summary = forecast_results.summary_frame(alpha=0.10)
4. Create results DataFrame with actual vs predicted
5. Plot and export
```

### Output Files Naming Convention
- Format: `Q{question}_{COUNTRY}_{description}.{ext}`
- Examples:
  - `Q1_UK_unemp_inf_changes.png`
  - `Q2_DEU_model_comparison.csv`
  - `Q3_GBR_graph_ARDL23.png`
  - `Q4_GBR_forecast_MSE.csv`

## Common Issues and Solutions

### Issue 1: Boolean Dummy Variables Error
**Problem:** Seasonal dummies as `True/False` cause regression errors
**Solution:** Use `pd.get_dummies(..., dtype=int)` to get 0/1 encoding

### Issue 2: Sample Size Mismatch
**Problem:** Different models trained on different samples due to NaN handling
**Solution:** Always call `.dropna()` after creating all lags for each country's dataset

### Issue 3: Forecast Variable Not Found
**Problem:** Out-of-sample forecasting fails due to missing lag variables
**Solution:** Use the full prepared dataset (`df_q2` or `df_q2_gbr`), not the filtered training set

### Issue 4: Date Filtering
**Problem:** Quarterly data filtering confusion
**Solution:** Use first day of quarter for start dates:
- 1991Q2 → `'1991-04-01'`
- 2015Q4 → `'2015-12-31'` (end date)

## Running the Analysis

### Complete Fresh Run
```python
# In Jupyter:
1. Open Time-Series-Forecasting-UK-Germany-checkpoint.ipynb
2. Run "Kernel > Restart & Run All"
3. Wait for all cells to complete (~2-5 minutes)
4. Check Output/ directory for generated files
```

### Partial Execution
**Important:** Many cells depend on previous cells defining models and DataFrames

Required execution order:
- Germany: Cells 1-2 → 8-13 → 14-18 → 19-20
- UK: Cells 1-2 → 21-25 → 26-29 → 30

### Verifying Outputs
Expected file count in `Output/`:
- **Germany:** 8 files (5 PNGs + 3 CSVs)
- **UK:** 8 files (5 PNGs + 3 CSVs)
- **Total:** ~16 files

## Git Workflow

### Current Branch
**Branch:** `claude/claude-md-mibiyb5wyue96ohw-011Rxq48AfPjQW5pp5ajEAa5`
This is a feature branch for Claude-generated documentation.

### Commit Guidelines
- Use descriptive messages focused on "why" not "what"
- Example: "Add CLAUDE.md to guide AI assistants through analysis workflow"
- Run git commands sequentially with `&&` for dependent operations

### Important Files Not to Commit
- `Output/` directory (generated files)
- `.ipynb_checkpoints/` (Jupyter autosaves)
- `__pycache__/` (Python bytecode)

## AI Assistant Best Practices

### When Modifying Code

1. **Always read the notebook first** - Don't propose changes without understanding current implementation
2. **Preserve the analysis structure** - This is academic work; maintain methodological integrity
3. **Don't over-engineer** - This is a completed academic project, not production software
4. **Test changes** - If modifying statistical code, verify results match expected outputs
5. **Maintain reproducibility** - Any changes must allow the notebook to run top-to-bottom

### When Adding Features

1. **Question necessity** - This is a completed assignment; new features may not be appropriate
2. **Match existing style** - Use the same naming conventions and patterns
3. **Document thoroughly** - Academic context requires clear explanations
4. **Preserve outputs** - Don't break existing visualizations or CSV exports

### When Debugging

1. **Check cell execution order** - Many errors come from out-of-order execution
2. **Verify data types** - Common issue with dummy variables (bool vs int)
3. **Inspect sample sizes** - Models must use same observations for valid comparison
4. **Review date filters** - Quarterly date logic can be tricky

### When Explaining Code

1. **Reference Stata origins** - This is a translation from Stata; context matters
2. **Explain statistical concepts** - Don't assume familiarity with ARDL, AIC, etc.
3. **Highlight academic integrity** - This is personal work, separate from group assignment
4. **Use precise terminology** - "Change in unemployment" not just "unemployment"

## Statistical Concepts Reference

### Models
- **AR(p):** Autoregressive model with p lags of dependent variable
- **ARDL(p,q):** Autoregressive Distributed Lag with p lags of Y, q lags of X
- **OLS:** Ordinary Least Squares regression

### Diagnostics
- **AIC:** Akaike Information Criterion (lower is better)
- **Breusch-Godfrey:** Test for serial correlation in residuals
- **ACF/PACF:** Auto/Partial autocorrelation functions for lag selection

### Evaluation
- **MAE:** Mean Absolute Error = average of |actual - forecast|
- **MSE:** Mean Squared Error = average of (actual - forecast)²
- **Out-of-sample:** Testing on data not used for model training

## Project Context Notes

### Academic Integrity
- This notebook is **sole original work** by the author
- Original assignment was a **group project in Stata**
- This Python version was created **independently** to demonstrate skills
- Original assignment brief and Stata code are **NOT** in this repository

### Data Attribution
- Data source: OECD (publicly available)
- Dataset included for reproducibility
- Covers multiple countries but analysis focuses on UK and Germany

### Usage Restrictions
- Educational/portfolio purposes
- Not for commercial use
- Maintain attribution to original author

## Version Information

- **Last Updated:** 2025-11-23
- **Python Version:** 3.x
- **Key Libraries:** pandas, statsmodels, matplotlib, scikit-learn
- **Notebook Format:** Jupyter (.ipynb)

---

**For questions or issues with this guide, refer to the repository owner's GitHub profile.**
