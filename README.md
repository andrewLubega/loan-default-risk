# Loan Default Risk

## Question

Using only what a lender knows when someone applies, which loans are likely to default?

## Findings

![Actual and predicted default rates by risk group](images/default_by_risk_group.png)

- **The model separates risk.** Among 283,026 loans from 2015, the riskiest fifth defaulted 24.0% of the time, compared with 6.4% for the safest fifth.
- **It beats credit score alone, but modestly.** Its AUC was 0.643, compared with 0.601 using only credit score.
- **Credit score matters most, followed by income.** Among all 2011 to 2015 loans studied, borrowers with scores below 680 defaulted 18.3% of the time, compared with 5.8% for scores of 740 and above.
- **Suggested cutoff: approve the safest 80%.** This would avoid 32.3% of defaults while declining 17.9% of good borrowers. It makes sense if one default costs about as much as the profit from four good loans.

## Data

LendingClub accepted loans, 2007 to 2018, [available on Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club) as `accepted_2007_to_2018Q4.csv`. The raw file is about 1.6 GB and is not stored in this repo.

## Method

1. Loaded only the columns known at application, plus the issue date and final status
2. Kept finished loans, counting Charged Off and Default as defaults
3. Limited the analysis to 36-month loans from 2011 to 2015, so nearly all had time to finish
4. Compared default rates by credit score, income and purpose
5. Trained a logistic regression on 2011 to 2014 loans and tested it on 2015 loans
6. Estimated the effect of different approval cutoffs

## Limitations

- The data only includes approved loans, so the results may not apply to people LendingClub turned down.
- The model predicted slightly fewer defaults than actually happened in 2015, so it would need regular updates.
- The data I used doesn't include profit per loan, so the cutoff depends on an assumption about what a default costs.
- I chose the cutoff using the 2015 test loans, so it should be checked on newer loans.
- I did not test for fairness. Income and home ownership can be linked to race, age and other protected traits, so a lender would need a fair lending review before using a model like this.

## How to run

1. Clone this repo and create a virtual environment
2. Run `pip install -r requirements.txt`
3. Create a `data` folder and save the dataset in it as `accepted_2007_to_2018Q4.csv`
4. Open the notebook in `notebooks/`