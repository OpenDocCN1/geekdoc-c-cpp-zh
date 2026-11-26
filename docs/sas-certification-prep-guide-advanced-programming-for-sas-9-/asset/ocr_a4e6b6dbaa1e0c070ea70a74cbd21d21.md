+   - all possible combinations (1-way, 2-way, and 3-way) of the three class variables:
+     - Employee_Gender
+     - Department
+     - Department and Employee_Gender
+     - Employee_Country
+     - Employee_Country and Employee_Gender
+     - Employee_Country and Department
+     - Employee_Country and Department and Employee_Gender
+   - the entire data set.

A partial view of the output data set is shown below:

| Obs | Employee_Country | Department | Employee_Gender | _TYPE_ | _FREQ_ | average |
|---|---|---|---|---|---|---|
| 1 | | | | 0 | 1049 | $33,807 |
| 2 | | | Female | 1 | 479 | $32,511 |
| 3 | | | Male | 1 | 575 | $34,791 |
| 4 | | Accounts | | 2 | 17 | $40,026 |
| 5 | | Accounts Management | | 2 | 9 | $44,131 |
| 6 | | Administration | | 2 | 121 | $30,367 |
| 7 | | Concession Management | | 2 | 11 | $33,839 |
| 8 | | Engineering | | 2 | 31 | $29,615 |
| 9 | | Executives | | 2 | 4 | $286,333 |
| 10 | | Group Financials | | 2 | 3 | $44,032 |

# Understanding Types

Each combination of class variables that is used to calculate and group statistics for PROC MEANS is called a type.

For example, the following basic PROC MEANS step specifies the three class variables a, b, and c:

```
proc means data=lib.dataset mean;
class a b c;
var salary;
output out=summary1
mean=average;
run;
```

This PROC MEANS step generates seven possible types (combinations of the three variables):