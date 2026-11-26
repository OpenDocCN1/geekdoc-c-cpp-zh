data set and produces messages in the SAS log, but it does not create a report or other output.

# The PROC Step

If you add a PROC PRINT step to this same example, the program produces the same new data set as before, but it also creates the following report:

```
data work.admit2;
   set cert.admit;
   where age>39;
   run;
   proc print data=work.admit2;
   run;
```

# Figure 2.1 PRINT Procedure Output

| Obs | ID | Name | Sex | Age | Date | Height | Weight | ActLevel | Fee |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2523 | Johnson, R | F | 43 | 31 | 63 | 137 | MOD | 149.75 |
| 2 | 2539 | LaMance, K | M | 51 | 4 | 71 | 158 | LOW | 124.80 |
| 3 | 2568 | Eberhardt, S | F | 49 | 27 | 64 | 172 | LOW | 124.80 |
| 4 | 2571 | Nunelly, A | F | 44 | 19 | 66 | 140 | HIGH | 149.75 |
| 5 | 2575 | Quigley, M | F | 40 | 8 | 69 | 163 | HIGH | 124.80 |
| 6 | 2578 | Cameron, L | M | 47 | 5 | 72 | 173 | MOD | 124.80 |
| 7 | 2579 | Underwood, K | M | 60 | 22 | 71 | 191 | LOW | 149.75 |
| 8 | 2584 | Takahashi, Y | F | 43 | 29 | 65 | 123 | MOD | 124.80 |
| 9 | 2589 | Wilcox, E | F | 41 | 16 | 67 | 141 | HIGH | 149.75 |
| 10 | 2595 | Warren, C | M | 54 | 7 | 71 | 183 | MOD | 149.75 |

# Other Procedures

SAS programs often invoke procedures that create output in the form of a report, as is the case with the FREQ procedure:

```
proc freq data=sashelp.cars;
   table origin*DriveTrain;
   run;
```