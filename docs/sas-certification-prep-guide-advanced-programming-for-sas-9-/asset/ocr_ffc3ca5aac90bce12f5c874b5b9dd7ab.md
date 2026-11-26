```
d. proc append data=work.flights work.london;
run;
```

Correct answer: b

PROC APPEND uses the BASE= and DATA= arguments. BASE=SAS-data-set names the data set to which you want to add observations. DATA=SAS-data-set names the SAS data set containing observations that you want to append to the end of the SAS data set specified in the BASE= argument.

7. What happens when the following program is submitted?

```
proc append base=staff.marketing
data=staff.sales force;
run;
```

| Variable | Type | Length |
|---|---|---|
| LastName | char | 12 |
| FirstName | char | 10 |
| EmpID | char | 5 |
| Office | char | 4 |
| Phone | char | 12 |

| Variable | Type | Length |
|---|---|---|
| LastName | char | 20 |
| FirstName | char | 10 |
| EmpID | char | 5 |
| Office | char | 4 |
| Phone | char | 12 |

+   a. The length of LastName is converted to 20 in Staff.Marketing.
+   b. LastName is dropped from Staff.Marketing.
+   c. Missing values are assigned to LastName observations that are read in from Staff.Sales.
+   d. Some of the values of LastName may be truncated in the observations that are read in from Staff.Sales.

Correct answer: d

If a DATA= data set contains variables that are longer than the corresponding variables in the BASE= data set, the FORCE option must be used with PROC APPEND. Using the FORCE option enables you to append the data sets. However, some of the variable values may be truncated in the observations that are read in from the DATA= data set.

8. Which program appends Work.April to Work.Y2003?