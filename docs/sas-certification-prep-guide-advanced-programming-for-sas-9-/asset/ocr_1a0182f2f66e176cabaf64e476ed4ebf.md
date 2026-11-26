| MemberType | TotalMiles |
| :--- | :--- |
| BRONZE | 3229225 |
| GOLD | 2903569 |
| SILVER | 4345169 |

Note: If you specify a GROUP BY clause in a query that does not contain a summary function, your clause is changed to an ORDER BY clause, and a message to that effect is written to the SAS log.

# Summary Functions

To summarize data, you can use the following summary functions with PROC SQL. Notice that some functions have more than one name to accommodate both SAS and SQL conventions. Where multiple names are listed, the first name is the SQL name.

| Function | Description |
| :--- | :--- |
| AVG, MEAN | mean or average of values |
| COUNT, FREQ, N | number of nonmissing values |
| CSS | corrected sum of squares |
| CV | coefficient of variation (percent) |
| MAX | largest value |
| MIN | smallest value |
| NMISS | number of missing values |
| PRT | probability of a greater absolute value of student's t |
| RANGE | range of values |
| STD | standard deviation |
| STDERR | standard error of the mean |
| SUM | sum of values |
| T | student's t value for testing the hypothesis that the population mean is zero |
| USS | uncorrected sum of squares |
| VAR | variance |