# STATS-506_FinalProject

## Run

Keep all files in the same folder. 

## Data

The cleaned file contains 402,791 adult observations pooled from four November CPS Voting and Registration Supplements. The models use the common sample of 309,841 civilian citizens with known turnout and registration and complete covariates. North Dakota is excluded. Conditional turnout is estimated among 252,532 registered respondents. [U.S. Census Bureau survey information](https://www.census.gov/topics/public-sector/voting/about.html)

## Results

The script creates a `results` folder beside the input files. `table1.csv` reproduces all nine rows of the paper’s main table. `figure1.pdf` shows the turnout curves, and `age_curve.csv` provides their values and pointwise confidence intervals. The script also saves the demographic composition comparison, age-by-election tests, counterfactuals, citizenship contrasts, descriptive counts and logit coefficients.
