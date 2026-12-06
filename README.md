# LTV D30 prediction

Take-home assessment: predict LTV D30 (average revenue per user in the first 30 days after install) by user segment, for a user acquisition campaign.

## Files

- `LTV.ipynb` — notebook with code, outputs and the report
- `Case2_Spendings_Dataset.csv` — dataset
- `Technical_Assessment.pdf` — task description

## Approach

LTV D30 is computed per segment (Country × Platform × Device × Is_Vegan × Has_twitter) over mature install dates and modelled with a linear regression on log(LTV). On a time-based test set, it beats segment averages (MAPE 3.6% vs 4.1%). Cohorts younger than 30 days are excluded from training. Assumption: a missing day means zero spend (see the sensitivity check in the notebook).

## How to run

Keep the CSV in the same folder as the notebook and run all cells top to bottom (Python 3, pandas, numpy, matplotlib, statsmodels).
