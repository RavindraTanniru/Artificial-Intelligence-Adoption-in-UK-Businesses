# UK Business AI Adoption (2023-Q3 to 2026-Q2): Statistical Analysis

This repository contains the Python analysis notebook, visual outputs, and LaTeX report investigating artificial intelligence (AI) adoption across UK businesses using a balanced longitudinal panel dataset ($N = 780$ observations across 12 quarterly periods from `2023-Q3` to `2026-Q2`, 13 UK industry sectors, and 5 business size bands).

## Research Questions
- **RQ1 (Time Trend):** How has active AI adoption (`Using_AI_Pct`) changed over time, analysed using quarterly trend inspection and Ordinary Least Squares (OLS) simple linear regression?
- **RQ2 (Industry Differences):** Are there statistically significant differences in AI adoption rates across UK business industries, evaluated using the non-parametric Kruskal--Wallis $H$ test and ordered boxplots?
- **RQ3 (Business Size):** Does business size relate to AI adoption, examined using Pearson correlation, OLS linear regression on `Size_Rank`, and size-band comparisons?
- **RQ4 (Current Use vs. Future Planning):** How do active AI usage rates (`Using_AI_Pct`) compare with future AI planning rates (`Planning_AI_Pct`), explored via descriptive statistics and side-by-side boxplots?

## Methods & Tools
All statistical tests were evaluated at a two-sided significance level of $\alpha = 0.05$ in Python (`pandas`, `scipy`, `statsmodels`, `matplotlib`), paired with effect sizes, diagnostic checks, and critical evaluations of methodological limitations (including observational data structure, bivariate scope, and panel/distribution assumptions). The written report is formatted in Overleaf LaTeX with Harvard-style referencing and an AI Use Declaration.
