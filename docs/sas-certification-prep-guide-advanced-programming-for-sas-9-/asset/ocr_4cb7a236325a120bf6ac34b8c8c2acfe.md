```
prefix=Ctarget;
run;
```

# Table 16.16 Output Data Set: Work.Ctarget2

| Obs | Month | Ctarget1 | Ctarget2 | Ctarget3 |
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

Note: The RENAME=data set option can also be used with PROC TRANSPOSE to change variable names.

```
proc transpose data=sasuser.ctargets
out=work.ctarget2 (rename=(col1=Ctarget1
col2=Ctarget2 col3=Ctarget3))
name=Month;
run;
```

The default label for the _NAME_ variable is NAME OF FORMER VARIABLE. To see this, print the transposed data set using PROC PRINT with the LABEL option. You can use a LABEL statement to override the default label.

```
proc transpose data=sasuser.ctargets
out=work.ctarget2
name=Month
prefix=Ctarget;
run;
proc print data=work.ctarget2 label;
label Month=MONTH;
run;
```