# Hypothesis Testing on US Certified Organic Livestock (Spreadsheet)

A statistical analysis in Google Sheets of certified organic livestock numbers by US state for 2008 and 2011. It tests whether livestock totals changed significantly over time, and whether the West and South regions differ, choosing between parametric and non-parametric tests based on the data.

## Dataset

Certified organic beef cows, milk cows, other cows, hogs and pigs, and sheep and lambs for 50 US states, for 2008 and 2011, with a region for each state (West, South, Midwest, Northeast).

## Questions tested

1. Did total certified organic livestock per state change between 2008 and 2011? (paired comparison, same 50 states)
2. Do West and South states differ in total certified organic livestock in 2011? (two independent groups)

## Method

- Cleaned the data: clear column labels, removed the US total row, and treated blank 2011 cells as zero, consistent with the zeros recorded for 2008.
- Calculated descriptive statistics for both years.
- Checked normality of the paired differences with skewness, kurtosis and a Shapiro-Wilk test. The differences are strongly skewed (skewness 3.76), so a rank-based test is the better choice.
- Ran a paired t-test and a Wilcoxon signed-rank test for the 2008 to 2011 change.
- Ran a Welch t-test and a Mann-Whitney U test for West against South.
- Estimated the power of the paired test and the smallest change it could detect.
- Interpreted Type I and Type II errors and wrote plain-language advice for a policymaker.

## Results

| Test | Statistic | p-value | Decision (alpha 0.05) |
|---|---|---|---|
| Paired t-test, 2008 vs 2011 | t = 0.367 | 0.715 | Fail to reject H0 |
| Wilcoxon signed-rank, 2008 vs 2011 | z = -0.169 | 0.866 | Fail to reject H0 |
| Welch t-test, West vs South (2011) | t = 0.885 | 0.385 | Fail to reject H0 |
| Mann-Whitney U, West vs South (2011) | z = 2.084 | 0.037 | Reject H0 |

- The average state moved from about 9,517 to about 9,847 certified organic animals, but the change is small compared with the variation between states and is not statistically significant.
- The paired test has low power (about 6.6% at the observed effect) and could only reliably detect a change of about 2,500 animals per state, so a smaller real change could be hidden.
- West states typically hold more organic livestock than South states (median 5,274 against 659.5). The comparison of means found no significant difference, but the rank-based test did, because a few very large states dominate the averages.

## Files

- `Organic_Livestock_Hypothesis_Testing.xlsx`: the completed workbook with three sheets: Summary, Hypothesis Tests and State Organic Livestock. All statistics are calculated with formulas.

## Notes

- Wilcoxon and Mann-Whitney p-values use the normal approximation with tie correction.
- The Shapiro-Wilk p-value was calculated outside Sheets, because Sheets has no Shapiro-Wilk function.

## Author

Abdulrahim
