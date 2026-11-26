# Figure 8.2 Multiple BY Group Variables: Manager and JobType

| # | Manager | JobType | WageRate | Yearly | Payroll | FIRST.Manager | LAST.Manager | FIRST.JobType | LAST.JobType |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Coxe | 3 | 3392.50 | 40710.00 | 40710.00 | 1 | 0 | 1 | 1 |
| 2 | Coxe | 50 | 3420.00 | 41040.00 | 41040.00 | 0 | 0 | 1 | 0 |
| 3 | Coxe | 50 | 6662.50 | 82350.00 | 123390.00 | 0 | 0 | 0 | 1 |
| 4 | Coxe | 240 | 13.65 | 27300.00 | 27300.00 | 0 | 0 | 1 | 0 |
| 5 | Coxe | 240 | 4522.50 | 54270.00 | 81570.00 | 0 | 1 | 0 | 1 |
| 6 | Delgado | 240 | 2960.00 | 35520.00 | 35520.00 | 1 | 0 | 1 | 0 |
| 7 | Delgado | 240 | 5260.00 | 63120.00 | 98640.00 | 0 | 0 | 0 | 1 |
| 8 | Delgado | 420 | 1572.50 | 18870.00 | 18870.00 | 0 | 0 | 1 | 0 |
| 9 | Delgado | 420 | 3819.20 | 45830.40 | 64700.40 | 0 | 0 | 0 | 1 |
| 10 | Delgado | 440 | 1813.30 | 21759.60 | 21759.60 | 0 | 1 | 1 | 1 |
| 11 | Overby | 1 | 6855.90 | 82270.80 | 82270.80 | 1 | 0 | 1 | 1 |
| 12 | Overby | 5 | 4045.80 | 48549.60 | 48549.60 | 0 | 0 | 1 | 1 |
| 13 | Overby | 10 | 4480.50 | 53766.00 | 53766.00 | 0 | 0 | 1 | 1 |
| 14 | Overby | 20 | 5910.80 | 70929.60 | 70929.60 | 0 | 0 | 1 | 0 |
| 15 | Overby | 20 | 9073.80 | 108885.60 | 179815.20 | 0 | 1 | 0 | 1 |

You can generate a sum for the annual payroll by job type for each manager. The example below shows the payroll sum for only two managers, Coxe and Delgado.

```
proc print data=work.budget2 noobs;
   by manager;
   var jobtype;
   sum payroll;
   where manager in ('Coxe', 'Delgado');
   format payroll dollar12.2;
run;
```

# Figure 8.3 Payroll Sum by Job Type and Manager

# Manager=Coxe

| JobType | Payroll |
|---|---|
| 3 | $40,710.00 |
| 50 | $123,390.00 |
| 240 | $81,570.00 |
| Manager | $245,670.00 |

# Manager=Delgado

| JobType | Payroll |
|---|---|
| 240 | $96,640.00 |
| 420 | $64,700.40 |
| 440 | $21,759.60 |
| Manager | $185,100.00 |
| | $430,770.00 |