+   Sasuser.Ctargets has one variable for each month and one observation for each year.

# Table 16.13 SAS Data Set Sasuser.Ctargets (selected variables)

| Year | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| 1997 | 192284420 | 86376721 | 28526103 | 260386468 | 109975326 | 102833104 |
| 1998 | 108645734 | 147656369 | 202158055 | 41160707 | 264294440 | 267135485 |
| 1999 | 85730444 | 74168740 | 39955768 | 312654811 | 318149340 | 187270927 |

Using arrays was a good solution because the orientation of the data sets differed. An alternate solution is to transpose Sasuser.Ctargets using PROC TRANSPOSE, and then merge the transposed data set with Sasuser.Monthsum by the values of Year and Month.

General form, PROC TRANSPOSE:

```
PROC TRANSPOSE <DATA=input-data-set>
<OUT=output-data-set>
<NAME=variable-name>
<PREFIX=variable-name>;
BY <DESCENDING> variable-1
<<<DESCENDING> variable-n>
<NOTSORTED>;
VAR variable(s);
```

RUN;
where
DATA=input-data-set
names the SAS data set to transpose.
OUT=output-data-set
names the output data set.
NAME=variable-name
specifies the name for the variable in the output data set that contains the name of the
variable that is being transposed to create the current observation.
PREFIX=variable-name
specifies a prefix to use in constructing names for transposed variables in the output data set.
For example, if PREFIX=VAR, the names of the variables are VAR1, VAR2, ...VARn
BY statement
is used to transpose each BY group.
VAR variable(s)
names one or more variables to transpose.

Note: If output-data-set does not exist, PROC TRANSPOSE creates it by using the
DATA n naming convention.

Note: If you omit the VAR statement, the TRANSPOSE procedure transposes all of the
numeric variables in the input data set that are not listed in another statement.

Note: You must list character variables in a VAR statement if you want to transpose
them.