# Figure 5.1 Correct PRINT Procedure Output

# The SAS System

| Obs | ID | Name | Actlevel | Fee |
|---|---|---|---|---|
| 1 | 2458 | Murray, W | HIGH | 85.20 |
| 2 | 2462 | Almers, C | HIGH | 124.80 |
| 3 | 2501 | Bonaventure, T | LOW | 149.75 |
| 4 | 2523 | Johnson, R | MOD | 149.75 |
| 5 | 2539 | LaMance, K | LOW | 124.80 |
| 6 | 2544 | Jones, M | HIGH | 124.80 |
| 7 | 2552 | Reberson, P | MOD | 149.75 |
| 8 | 2565 | King, E | MOD | 149.75 |
| 9 | 2563 | Pitts, D | LOW | 124.80 |
| 10 | 2568 | Eberhardt, S | LOW | 124.80 |
| 11 | 2571 | Nunnely, A | HIGH | 149.75 |
| 12 | 2572 | Oberon, M | LOW | 85.20 |
| 13 | 2574 | Peterson, V | MOD | 149.75 |
| 14 | 2575 | Quigley, M | HIGH | 124.80 |
| 15 | 2578 | Cameron, L | MOD | 124.80 |
| 16 | 2579 | Underwood, K | LOW | 149.75 |
| 17 | 2584 | Takahashi, Y | MOD | 124.80 |
| 18 | 2586 | Derber, B | HIGH | 85.20 |
| 19 | 2588 | Ivan, H | LOW | 85.20 |
| 20 | 2589 | Wilcox, E | HIGH | 149.75 |
| 21 | 2595 | Warren, C | MOD | 149.75 |

Remember to check the SAS log again to verify that your program ran correctly.

# Log 5.2 SAS Log: No Error Messages

```
9321 data work.admitfee;
9322 set cert.admit;
9323 run;

NOTE: There were 21 observations read from the data set CERT.ADMIT.
NOTE: The data set WORK.ADMITFEE has 21 observations and 9 variables.
NOTE: DATA statement used (Total process time):
      real time 0.00 seconds
      cpu time 0.00 seconds

9324 proc print data=work.admitfee;
9325 var id name actlevel fee;
9326 run;

NOTE: There were 21 observations read from the data set WORK.ADMITFEE.
NOTE: PROCEDURE PRINT used (Total process time):
      real time 0.01 seconds
      cpu time 0.01 seconds
```