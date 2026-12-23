# credit-risk-analysis
# Credit Risk Analysis

I built this project to understand what makes some borrowers more likely to default on their loans.

**https://app.powerbi.com/view?r=eyJrIjoiZTM1ODdjMjItZTRlZC00OWIwLWEzYWItMWI3NWQwN2RjNDNhIiwidCI6IjJjODZiYmZjLThkMDQtNDFmZi1hODNhLTk0MmYwNzVlMGY2MCIsImMiOjl9**

## About the Project
For this project, I used a public [Kaggle dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) with around 32,000 loan records. I started by cleaning the data using Python, then used SQL to explore it and answer some questions about loan defaults. Finally, I built an interactive dashboard in Power BI to present the results.

During data cleaning, I came across some unusual values, such as borrowers over 100 years old and a 21-year-old with 123 years of work experience. I also filled missing interest rates using the median rate for each loan grade.

## What I Found
- Around 22% of the loans ended in default.
- Default rates jumped from 21% for grade C loans to 59% for grade D.
- Borrowers with lower incomes defaulted more (40%) than those with higher incomes (9%).
- Debt consolidation had the highest default rate among loan purposes, at 29%.
- Borrowers with a previous default were about twice as likely to default again.

## My Recommendations
- Review loans graded D or lower more carefully.
- Check whether the loan amount is reasonable compared to the borrower’s income.
- Consider previous defaults, but don’t use them as the only reason to reject someone.

## Limitations
The dataset has no dates, so I couldn’t look at how default rates changed over time. These findings show patterns in the data, not necessarily their causes.
