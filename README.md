# U.S. Fertility Rate Analysis (2016–2024)

## Project Overview

This project examines the relationship between socioeconomic and demographic characteristics and fertility rates in the United States from 2016–2024 using multiple linear regression.

Originally developed as part of a collaborative graduate research project at Fordham University, this analysis evaluates the explanatory and predictive contributions of socioeconomic factors while accounting for demographic differences across age groups.

## Individual Contribution

This repository showcases my individual contribution to the research project, including:

- Regression model development and implementation
- Multicollinearity detection and model specification
- Statistical inference and hypothesis testing
- Predictive performance evaluation
- Data visualization and interpretation of empirical results

## Technical Skills & Tools

**Programming Language:** Python

**Libraries:** pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn

**Statistical Methods:** Multiple linear regression, variance inflation factors (VIF), correlation analysis, dummy variable encoding, partial and overall F-tests, coefficient t-tests, adjusted R-squared, and predictive error metrics.

**Environment:** Jupyter Notebook

## Dataset

The dataset consists of 216 observations spanning four U.S. geographic regions and six reproductive age groups from 2016–2024.

Socioeconomic predictors include marriage rates, educational attainment, employment, unemployment, working hours, women's wages, household income, and health insurance coverage.

A chronological training and testing split was implemented to evaluate predictive performance.

## Methodology

Five regression specifications were developed and evaluated:

- **Model 1:** Baseline regression with eight socioeconomic predictors.
- **Model 2:** Reduced specification excluding average working hours.
- **Model 3:** Further reduced specification excluding average women's wages.
- **Model 4:** Expanded specification incorporating socioeconomic predictors and age-group controls.
- **Model 5:** Age-only regression serving as a demographic baseline.

## Model Performance

| Model | Predictors | Training R² | Adjusted R² | Testing R² |
|---|---:|---:|---:|---:|
| Model 1 | 8 | 0.6570 | 0.6397 | 0.7325 |
| Model 2 | 7 | 0.6542 | 0.6391 | 0.7285 |
| Model 3 | 6 | 0.5307 | 0.5133 | 0.5168 |
| **Model 4** | **12** | **0.9699** | **0.9676** | **0.9615** |
| Model 5 | 5 | 0.9483 | 0.9467 | 0.9311 |

**Model 4 Predictive Performance**

- Testing R²: 0.9615
- Mean Absolute Error (MAE): 5.3072
- Root Mean Squared Error (RMSE): 6.5235

## Key Findings

- Age-group controls substantially improve model performance.
- Socioeconomic predictors collectively provide statistically significant explanatory power beyond demographic controls under conventional OLS assumptions.
- Five of the seven socioeconomic predictors in Model 4 are individually statistically significant at the 5% level.
- Substantial multicollinearity persists despite strong predictive performance, highlighting the distinction between predictive accuracy and coefficient interpretability.

## Limitations & Future Research

The analysis is subject to multicollinearity, aggregation limitations, and conventional OLS assumptions. Estimated relationships represent statistical associations rather than causal effects.

Future research could incorporate additional socioeconomic variables, lagged predictors, and panel data regression techniques.

## Repository Structure

- `fertility_regression_analysis.ipynb` — Complete statistical analysis, Python implementation, visualizations, and interpretation.
- `README.md` — Project overview and key findings.

## Data Availability

The underlying dataset was constructed as part of a collaborative academic research project and is not publicly distributed through this repository. This repository focuses on my individual statistical modeling and analytical contributions. Running the notebook requires access to the original dataset.
