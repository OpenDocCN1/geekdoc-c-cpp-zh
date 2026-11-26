PROC APPEND. Using the FORCE option enables you to append the data sets. However, missing values are assigned to the DATA= variable values for the variable whose type did not match.

# Example

In the SAS data set Work.Allemps, the variable Phone is a character variable. In the SAS data set Work.Newemps, Phone is a numeric variable. You can use PROC CONTENTS to view the attributes of the variables in each data set.

```
proc contents data=work.allemps;
run;
```

| # | Variable | Type | Len |
|---|----------|------|-----|
| 5 | Division | Char | 30 |
| 1 | EmpID | Char | 6 |
| 2 | LastName | Char | 15 |
| 4 | Location | Char | 13 |
| 3 | Phone | Num | 8 |

```
proc contents data=work.newemps;
run;
```

| # | Variable | Type | Len |
|---|----------|------|-----|
| 5 | Division | Char | 30 |
| 1 | EmpID | Char | 6 |
| 2 | LastName | Char | 15 |
| 4 | Location | Char | 13 |
| 3 | Phone | Char | 4 |

When the following program is submitted, the SAS log indicates that there is a type mismatch for the variable Phone and that data sets were not appended.

```
proc append base=work.allemps data=work.newemps;
run;
```

# Table 14.13 SAS Log

```
NOTE: Appending WORK.NEWEMPS to WORK.ALLEMPS.
WARNING: Variable Phone not appended because of type mismatch.
ERROR: No appending done because of anomalies listed above.
NOTE: The FORCE option to append these files.
NOTE: 0 observations added.
NOTE: The data set WORK.ALLEMPS has 550 observations and 5 variables.
NOTE: Statements not processed because of errors noted above.
NOTE: PROCEDURE APPEND used (Total process time):
real time 0.08 seconds
cpu time 0.01 seconds
NOTE: The SAS System stopped processing this step because of errors.
```