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

The dataset was split chronologically into training, validation, and testing sets to simulate a realistic forecasting scenario.

Feature standardization for logistic regression was fitted exclusively on the training data.

Models were evaluated using classification accuracy, macro F1-score, and confusion matrices.

## Key Findings

### Home-Field Advantage

- Home teams won 45.89% of matches, compared to 28.27% for away teams in the historical analysis.
- Home teams scored approximately 0.3824 more goals per match.
- A paired t-test identified a statistically significant difference in scoring performance, subject to its assumptions (p < 0.001).
- The 2020–21 season was a notable historical exception, with away wins exceeding home wins.

### Half-Time Performance

- Home teams leading at half-time won 80.83% of matches, compared to 70.13% for away teams leading at half-time.
- Home teams recovered from half-time deficits to draw or win 29.87% of matches, compared to 19.17% for away teams trailing at half-time.
- A chi-square test identified a statistically significant association between half-time and full-time outcomes, subject to its assumptions (p < 0.001).

### Predictive Modeling Results

| Model | Test Accuracy | Macro F1-Score |
|---|---:|---:|
| Majority-Class Baseline | 41.70% | 0.1962 |
| Logistic Regression | **50.97%** | **0.3706** |
| Decision Tree | 47.49% | 0.3628 |

Logistic regression achieved the strongest overall performance, improving test accuracy by **9.27 percentage points** and macro F1-score by **0.1744** over the baseline.

Although both machine learning models outperformed the baseline, historical team performance alone provided limited predictive capability, particularly when predicting draws.

## Limitations and Future Work

- Repeated team appearances may violate statistical independence assumptions.
- Historical missingness limits the availability of certain match statistics.
- The test set contains 259 matches from the incomplete 2021–22 season in the dataset.
- Predictive features are limited to historical points and goal statistics.
- Logistic regression failed to correctly classify any of the 61 draws in the test set.

Future improvements could include more recent data, player-level statistics, injuries, starting lineups, team-strength ratings, alternative feature-engineering strategies, and additional machine learning models.

## Reproducing the Analysis

1. Download `results.csv` from the linked Kaggle dataset.
2. Open `premier_league_analysis.ipynb` using Jupyter Notebook or Google Colab.
3. Ensure the dataset is available in the notebook's working directory.
4. Install the required Python libraries if necessary:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy scikit-learn
   ```

5. Run all notebook cells sequentially.

## Project Notebook

[View the complete analysis, visualizations, and machine learning implementation](premier_league_analysis.ipynb)

## Author

Gerardo Burgos

Master of Data Science Student | University of California, San Diego

B.S. Cognitive Science — Specialization in Neuroscience | University of California, San Diego
