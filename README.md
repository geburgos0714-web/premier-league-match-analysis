# Premier League Match Outcome Analysis and Prediction

**Author:** Gerardo Burgos

## Project Overview

This project analyzes 11,113 English Premier League matches across 29 seasons to investigate home-field advantage, the relationship between half-time performance and final match outcomes, and the effectiveness of machine learning in predicting match results before kickoff.

The project combines exploratory data analysis, statistical hypothesis testing, historical feature engineering, and supervised machine learning to identify patterns and evaluate predictive performance.

## Dataset

- **Source:** [English Premier League Results — Kaggle](https://www.kaggle.com/datasets/irkaal/english-premier-league-results)
- **Coverage:** 1993–94 through April 2022
- **Observations:** 11,113 matches
- **Variables:** 23
- **Observations retained for predictive modeling:** 7,167

## Technical Skills and Tools

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy
- Scikit-learn
- Exploratory data analysis
- Data cleaning and preprocessing
- Statistical hypothesis testing
- Feature engineering
- Supervised machine learning
- Model evaluation

## Research Questions

### RQ1 — Home-Field Advantage

How significant is home-field advantage in the Premier League, and how has it evolved over time?

### RQ2 — Half-Time Performance and Match Outcomes

How does half-time performance relate to final match outcomes, and how frequently do teams recover from a half-time deficit?

### RQ3 — Predictive Modeling

How effectively can machine learning models predict Premier League match outcomes before kickoff using historical team performance?

## Methodology

### Data Exploration and Preprocessing

- Examined dataset dimensions, data types, missing values, and duplicate observations.
- Visualized historical patterns in missing data.
- Identified incomplete seasons and accounted for them in historical comparisons.
- Investigated descriptive statistics and historical performance trends.

### Statistical Analysis

- Paired t-test to evaluate differences in home and away scoring performance.
- 95% confidence interval for the mean goal difference.
- Conditional probability analysis of half-time and full-time outcomes.
- Chi-square test of independence to evaluate the association between half-time results and final match outcomes.

### Feature Engineering

Constructed six pre-match predictive features using each team's previous five matches within the same season:

- Home team average points earned.
- Home team average goals scored.
- Home team average goals conceded.
- Away team average points earned.
- Away team average goals scored.
- Away team average goals conceded.

Lagged rolling averages were implemented to exclude current-match information from the predictors and prevent target leakage from the current match.

### Machine Learning

Three classification models were evaluated:

- Majority-class baseline classifier.
- Logistic regression.
- Decision tree classifier.

The dataset was split chronologically into training, validation, and testing
