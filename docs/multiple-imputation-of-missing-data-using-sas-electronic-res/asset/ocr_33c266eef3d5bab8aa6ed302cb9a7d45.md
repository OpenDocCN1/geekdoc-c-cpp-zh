| Imputation Number | Imputed | N | Row % | N | Row % | N |
|---|---|---|---|---|---|---|
| 1 | No | 141 | 78.33 | 39 | 21.67 | 180 |
| | Yes | 14 | 70.00 | 6 | 30.00 | 20 |
| 2 | No | 141 | 78.33 | 39 | 21.67 | 180 |
| | Yes | 17 | 85.00 | 3 | 15.00 | 20 |
| 3 | No | 141 | 78.33 | 39 | 21.67 | 180 |
| | Yes | 14 | 70.00 | 6 | 30.00 | 20 |
| 4 | No | 141 | 78.33 | 39 | 21.67 | 180 |
| | Yes | 15 | 75.00 | 5 | 25.00 | 20 |
| 5 | No | 141 | 78.33 | 39 | 21.67 | 180 |
| | Yes | 12 | 60.00 | 8 | 40.00 | 20 |

The second step in the MI analysis of the INFARC and SELF_HELP variables involves estimation of category percentages and standard errors for each MI repetition data set. In this example, we use PROC FREQ with user-defined formats to estimate the percentages for each level of both variables. Use of ODS OUTPUT ONEWAY= produces the output data set of one-way percentage estimates for INFARC and SELF_HEALTH. We then employ a DATA step approach to calculate standard errors for each level per variable. Both the percentages and associated standard errors are needed for processing in PROC MIANALYZE. Note that an alternative approach would be use of the BINOMIAL option on the TABLES statement, however this would require separate TABLE statements for each level of the categorical variables and additional data processing to prepare the data set for PROC MIANALYZE (see Example 40.4 of the 9.4