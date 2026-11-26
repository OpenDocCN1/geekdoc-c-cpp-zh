+   a. proc print data=cert.credit;
+      by type;
+      run;
+   b. proc sort data=cert.credit;
+      by type ascending;
+      run;
+   c. proc sort data=cert.credit;
+      by type;
+      run;
+   d. proc sort data=cert.credit;
+      by type descending;
+      run;

# 5. What statement correctly describes a BY group?

+   a. It contains temporary variables that SAS creates for each BY variable.
+   b. It includes all observations with the same BY value.
+   c. It names a variable or variables by which the data set is sorted.
+   d. It is a method of processing observations from one or more SAS data sets that are grouped or ordered by one or more common variables.

# 6. How does SAS determine FIRST.variable?

+   a. When an observation is the first in a BY group, SAS sets the value of the FIRST.variable to 1. This happens when the value of the variable changed from the previous observation.
+   b. For all other observations in the BY group, the value of FIRST.variable is 0.
+   c. Both a and b.
+   d. When an observation is the last in a BY group, SAS sets the value of FIRST.variable to 1.

# 7. Which program creates the following output?

| Obs | Day | Flavor |
|---|---|---|
| 1 | 01 | CHOCOLATE |
| 2 | 01 | RASPBERRY |
| 3 | 01 | VANILLA |
| 4 | 02 | PEACH |
| 5 | 02 | VANILLA |
| 6 | 03 | CHOCOLATE |
| 7 | 04 | CHOCOLATE |
| 8 | 04 | PEACH |
| 9 | 04 | RASPBERRY |
| 10 | 05 | CHOCOLATE |
| 11 | 05 | STRAWBERRY |
| 12 | 05 | VANILLA |

```
a. proc sort data-cert.choices out-work.choices;
```