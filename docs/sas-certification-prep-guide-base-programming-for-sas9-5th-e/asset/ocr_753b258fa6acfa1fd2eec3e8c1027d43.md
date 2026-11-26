# Output 6.1 PROC PRINT: ID and VAR Statement Output

| IDnum | LastName | IDnum | Sex | JobCode | Salary |
|---|---|---|---|---|---|
| 1269 | CASTON | 1269 | M | NA1 | 41690.00 |
| 1935 | FERNANDEZ | 1935 | | NA2 | 51081.00 |
| 1417 | NEWKIRK | 1417 | . | NA2 | 52270.00 |
| 1839 | NORRIS | 1839 | F | NA1 | 43433.00 |
| 1111 | RHODES | 1111 | M | NA1 | 40586.00 |
| 1352 | RIVERS | 1352 | M | NA2 | 5379.80 |
| 1332 | STEPHENSON | 1332 | M | NA1 | 42178.00 |
| 1443 | WELLS | 1443 | F | NA1 | 422.74 |

# Selecting Observations

By default, a PROC PRINT step lists all the observations in a data set. You can control which observations are printed by adding a WHERE statement to your PROC PRINT step. There should be only one WHERE statement in a step. If multiple WHERE statements are issued, only the last statement is processed.

```
Syntax, WHERE statement:
WHERE where-expression;
where-expression specifies a condition for selecting observations. The where-expression can be any valid SAS expression.
```

# Example Code 1 Using the WHERE Statement in PROC PRINT

```
proc print data=cert.admit;
   var age height weight fee;
   where age>30;
run;
```

+   1. The VAR statement selects the variables Age, Height, Weight, and Fee and displays them in the output in that order.

+   2. The WHERE statement selects only the observations for which the value of Age is greater than 30 and prints them in the output.

The following output displays only the observations where the value of Age is greater than 30.