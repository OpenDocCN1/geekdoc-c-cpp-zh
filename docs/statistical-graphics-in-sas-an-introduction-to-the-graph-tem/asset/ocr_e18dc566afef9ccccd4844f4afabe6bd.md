![](bbox=[0.07, 0.1, 0.45, 0.34])

![](bbox=[0.48, 0.1, 0.86, 0.34])

PROC UNIVARIATE is run to get the quantiles (minimum, twenty-fifth percentile, median, seventy-fifth percentile, and maximum) for the variable Weight for each level of the classification variable Sex. The ODS OUTPUT statement is used to create an output data set containing the quantile information. This data set is not in the form that the BOXPLOTPARM statement expects, so a DATA step is used to get the data into the proper form. In the PROC UNIVARIATE table and ODS output data set, there is a variable Estimate with the quantiles and a variable Quantile with the quantile labels, which are as follows: 100% Max, 99%, 95%, 90%, 75% Q3, 50% Median, 25% Q1, 10%, 5%, 1%, 0% Min. Only the Max, Q3, Median, Q1, and Min statistics are needed for a basic box plot, and only those labels are expected (that is without the “n%” part). The DATA step statement quantile = scan(quantile, 2, ’ ’) extracts just the second value where values are delimited by blanks. This creates the labels that the BOXPLOTPARM statement expects. Upper, lower, and mixed case values work equally well. The statement if quantile ne ’ ’ discards observations with blank labels leaving the values labeled by: Max, Q3, Median, Q1, and Min. These values are displayed in Figure 1.65. Additional statistics could include: MEAN (data mean), OUTLIER (observation outside the lower and upper fences), FAROUTLIER (observation outside the lower and upper far fences), and STD (standard deviation).

# Figure 1.65 Input for a Parameterized Box Plot

Distribution of Weight By Sex

| Obs | Var Name | Sex | Quantile | Estimate |
|---|---|---|---|---|
| 1 | Weight | F | Max | 112.50 |
| 2 | Weight | F | Q3 | 102.50 |
| 3 | Weight | F | Median | 90.00 |
| 4 | Weight | F | Q1 | 84.00 |
| 5 | Weight | F | Min | 50.50 |
| 6 | Weight | M | Max | 150.00 |
| 7 | Weight | M | Q3 | 128.00 |
| 8 | Weight | M | Median | 107.25 |
| 9 | Weight | M | Q1 | 85.00 |
| 10 | Weight | M | Min | 83.00 |