# Loan Default Risk

**Status:** In progress

## Question

Using only what a lender knows when someone applies, which loans are likely to default?

## Findings

_To be added when the analysis is complete._

- Model performance:
- Riskiest segments:
- Suggested approval cutoff:

## Data

LendingClub accepted loans, 2007 to 2018, available on Kaggle as `accepted_2007_to_2018Q4.csv`. The raw file is about 1.6 GB and is not stored in this repo.

## Method

1. Load only the columns known at application, plus the issue date and final status
2. Keep finished loans, counting Charged Off and Default as defaults
3. Compare default rates by credit score, income, term and purpose
4. Train a logistic regression on older loans and test it on newer ones
5. Estimate the effect of different approval cutoffs

## Limitations

_To be added._

## How to run

1. Clone this repo and create a virtual environment
2. Run `pip install -r requirements.txt`
3. Create a `data` folder and save the dataset in it as `accepted_2007_to_2018Q4.csv`
4. Open the notebook in `notebooks/`
