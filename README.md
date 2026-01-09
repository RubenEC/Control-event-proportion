Repository for control event rate project

There are 3 main scripts:

**1. data_management.qmd:**
Data management; separate processing for ICU and cardio MAs.

For ICU meta-analyses the script:
- converts .tsa format to .csv and renames each file (original naming was confusing) 
- saves as separate csv files to results/csv icu
- selects MAs with >2 outcomes
- saves this as a list object in results/ma_icu.RDS

For cardiology meta-analyses the script:
- converts .xlsx format to .csv
- saves as separate csv files to results/csv cardio
- selects MAs with >2 outcomes
- saves this as a list object in results/ma_icu.RDS

**2. run regression.ipynb**
- runs the regression model separately for csv files for icu and cardio MAs.
- saves to results
- explores how TER can be negative

**3. describe_results.ipynb**
- descriptives and basic analyses of the results