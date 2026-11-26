# Output 15.14 N-Way Tables

| | | | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | \multicolumn{12}{c}{Table 1 of AG by WhiteCells} |
| | \multicolumn{12}{c}{Controlling for Survived-Dead} |
| | \multicolumn{12}{c}{WhiteCells} |
| AG | 750 | 1500 | 2300 | 2600 | 3000 | 31000 | 32000 | 35000 | 52000 | 79000 | 1000000 | Total |
| Absent | 0 0.00 0.00 0.00 | 1 0.56 8.33 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 8.33 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 8.33 33.33 | 12 66.67 |
| Present | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 16.67 100.00 | 1 5.56 16.67 100.00 | 0 0.00 0.00 0.00 | 2 11.11 33.33 66.67 | 6 33.33 |
| Total | 0 0.00 0.00 0.00 | 1 5.56 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 0.00 0.00 | 0 0.00 0.00 0.00 | 1 5.56 0.00 0.00 | 1 5.56 0.00 0.00 | 0 0.00 0.00 0.00 | 3 16.67 16.67 100.00 | 18 100.00 |

| | | | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | \multicolumn{12}{c}{Table 2 of AG by WhiteCells} |
| | \multicolumn{12}{c}{Controlling for Survived-Alive} |
| | \multicolumn{12}{c}{WhiteCells} |
| AG | 750 | 1500 | 2300 | 2600 | 3000 | 31000 | 32000 | 35000 | 52000 | 79000 | 1000000 | Total |
| Absent | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 25.00 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 25.00 50.00 | 1 6.67 25.00 50.00 | 4 26.67 |
| Present | 1 6.67 9.09 100.00 | 0 0.00 0.00 0.00 | 1 6.67 9.09 100.00 | 1 6.67 9.09 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 9.09 100.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 0 0.00 0.00 0.00 | 1 6.67 9.09 50.00 | 11 73.33 |
| Total | 1 6.67 | 0 0.00 | 1 6.67 | 1 6.67 | 1 6.67 | 0 0.00 | 1 6.67 | 0 0.00 | 0 0.00 | 1 6.67 | 2 13.33 | 15 100.00 |

# Creating Tables Using the LIST Option

When three or more variables are specified, the multiple levels of n-way tables can produce considerable output. Such bulky, often complex crosstabulations are often easier to read when they are arranged as a continuous list. Although this arrangement eliminates row and column frequencies and percentages, the results are compact and clear.

> TIP The LIST option is not available when you also specify statistical options.

To generate list output for crosstabulations, add a slash (/) and the LIST option to the TABLES statement in your PROC FREQ step.

```
Syntax, TABLE statement:
TABLES variable-1 *variable-2 <* ... *variable-n> / LIST;
```

Here are the options for two-way tables:

+   * variable-1 specifies table rows.
+   * variable-2 specifies table columns.

Tip: You can include up to 50 variables in a single multi-way table request.