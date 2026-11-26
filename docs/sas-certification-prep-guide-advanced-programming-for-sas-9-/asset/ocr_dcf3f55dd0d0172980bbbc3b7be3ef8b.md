```
name=quarter;
run;
d. proc transpose data=work.temp
out=work.temp1;
var=quarter;
index=quarter;
run;
```

Correct answer: b

You can use several options with PROC TRANSPOSE to give the variables in the output data set descriptive names. The NAME= option specifies a name for _NAME_ variable. The PREFIX= option specifies a prefix to use in constructing the names for the other variables in the output data set.

4. Which version of the data set Work.Sales2 is created by the following program?

![](bbox=[0.27, 0.33, 0.9, 0.36])

```
proc transpose data=work.sales
out=work.sales2;
name=week;
run;
by employee;
```

| Obs | Employee | Week1 | Week2 |
|---|---|---|---|
| 1 | Almers | 3393.50 | 2192.25 |
| 2 | Bonaventure | 5093.75 | 2247.50 |
| 3 | Johnson | 1813.30 | 2082.75 |
| 4 | LaMance | 1572.50 | 2960.00 |

a.

| Obs | Week | COL1 | COL2 | COL3 | COL4 |
|---|---|---|---|---|---|
| 1 | Week1 | 3393.50 | 5093.75 | 1813.30 | 1572.5 |
| 2 | Week2 | 2192.25 | 2247.50 | 2028.75 | 2960.0 |

b.

| Obs | Employee | Week | COL1 |
|---|---|---|---|
| 1 | Almers | Week1 | 3393.50 |
| 2 | Almers | Week2 | 2192.25 |
| 3 | Bonaventure | Week1 | 5093.75 |
| 4 | Bonaventure | Week2 | 2247.50 |
| 5 | Johnson | Week1 | 1813.30 |
| 6 | Johnson | Week2 | 2028.75 |
| 7 | LaMance | Week1 | 1572.50 |
| 8 | LaMance | Week2 | 2960.00 |

c.