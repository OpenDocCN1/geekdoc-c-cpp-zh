# Table 16.15 Output Data Set: Work.Target2

| Obs | _NAME_ | COL1 | COL2 | COL3 |
|---|---|---|---|---|
| 1 | Year | 1997 | 1998 | 1999 |
| 2 | Jan | 192284420 | 108645734 | 85730444 |
| 3 | Feb | 86376721 | 147656369 | 74168740 |
| 4 | Mar | 28526103 | 202158055 | 39955768 |
| 5 | Apr | 260386468 | 41160707 | 31265481 |
| 6 | May | 109975326 | 264294440 | 318149340 |
| 7 | Jun | 102833104 | 267135485 | 187270927 |
| 8 | Jul | 196728648 | 208694865 | 123394421 |
| 9 | Aug | 236996122 | 83456868 | 34273985 |
| 10 | Sep | 112413744 | 286846554 | 151565752 |
| 11 | Oct | 125401565 | 275721406 | 141528519 |
| 12 | Nov | 72551855 | 230488351 | 178043261 |
| 13 | Dec | 136042505 | 24901752 | 181668256 |

Notice that in the output data set, the variables are named _NAME_, COL1, COL2, and COL3.

_NAME_ is the default name of the variable that PROC TRANSPOSE creates to identify the source of the values in each observation in the output data set. This variable is a character variable whose values are the names of the variables that are transposed from the input data set. For example, in Work.Target2 the values in the first observation in the output data set come from the values of the variable Year in the input data set.

The remaining transposed variables are named COL1...COLn by default. In Work.Target2, the values of the variables COL1, COL2, and COL3 represent the target cargo revenue for each month in the years 1997, 1998, and 1999.

# Adding Descriptive Variable Names

You can use PROC TRANSPOSE options to give the variables in the output data set more descriptive names. The NAME= option specifies a name for the _NAME_ variable.

The PREFIX= option specifies a prefix to use in constructing names for transposed variables in the output data set. For example, if PREFIX=Ctarget, the names of the variables are Ctarget1, Ctarget2, and Ctarget3.

```
proc transpose data=sasuser.ctargets
out=work.ctarget2
name=Month
```