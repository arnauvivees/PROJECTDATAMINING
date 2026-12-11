# Hot Hand or Just Luck?

Personal Data Mining Project
Arnau Vives · u252980

## Project overview

This project investigates the hot hand effect in basketball:
does making a three-point shot increase the probability
of making the next one?

The objective is to understand whether shooting streaks
are related to previous successful shots or can be
explained by chance.

## Data collection

The original plan was to collect data from one player
across 20 different training sessions. Due to limited
court availability, the collection protocol was adapted.

The final dataset contains:

- 1,500 three-point shots.
- 2 players, with 750 shots each.
- 30 blocks of 50 shots.
- One collection day: December 5, 2026.
- The same shooting position (45 degrees).

The players alternated blocks of 50 shots, with Arnau
starting first.

A simple web application was developed with AI assistance
to record the results and automatically export them
as a CSV file.

## Methodology

The analysis includes:

- Data inspection, cleaning and preparation.
- Descriptive statistics and visualizations.
- Moving averages and autocorrelation.
- Conditional shooting probabilities.
- Streak length analysis.
- Association rules: support, confidence and lift.
- Permutation tests with 10,000 simulations.
- Predictive model comparison using MSE.

The main analysis combines both players, while individual
results are also examined where relevant.

## Main findings

The shooting percentage was 4.21 percentage points higher
after a successful shot than after a missed shot.

The overall permutation test produced a p-value of 0.0766.
The result is not significant at the main 5% significance
level, but it is significant at the exploratory 10% level.

The results suggest weak evidence of a possible hot hand
effect. However, longer streaks do not consistently
increase shooting accuracy, and the predictive improvement
obtained by using previous shots is very small.

## Limitations

Although the dataset contains 1,500 shots, the data
was collected from only two players on a single day.

Therefore, the results cannot be directly generalized
to other players or training days.

## How to run

1. Install Python and Jupyter Notebook.
2. Install pandas, numpy and matplotlib.
3. Open analysis.ipynb.
4. Make sure the CSV file is in the data folder.
5. Restart the kernel and run all cells.

## Course connections

This project applies concepts from the Data Mining
course, particularly:

- P1: Data Preparation.
- P2: Data Cleaning.
- P4: Basket Analysis and Association Rules.
- P9: Time Series and Forecasting.

## Use of AI

AI was used to assist with the development of the
data collection application, the implementation and
review of parts of the analysis code, and the
organization and revision of the documentation.