| Obs | SaleMon | RevCargo | Month | Year |
|---|---|---|---|---|
| 3 | DEC1997 | $196,504,413.00 | Dec | 1997 |
| 4 | FEB1997 | $177,671,530.40 | Feb | 1997 |
| 5 | JAN1997 | $171,520,869.10 | Jan | 1997 |
| 6 | JUL1997 | $197,163,278.20 | Jul | 1997 |
| 7 | JUN1997 | $190,560,828.50 | Jun | 1997 |
| 8 | MAR1997 | $196,591,378.20 | Mar | 1997 |
| 9 | MAY1997 | $196,261,573.20 | May | 1997 |
| 10 | NOV1997 | $190,228,066.70 | Nov | 1997 |
| 11 | OCT1997 | $196,957,153.40 | Oct | 1997 |
| 12 | SEP1997 | $190,535,012.50 | Sep | 1997 |

# Completing the Merge

When the data is structured correctly, Work.Monthsum2 and Work.Ctarget2 can be merged by the values of Year and Month as shown in the following program:

```
data work.merged;
   merge work.mthsum2 work.ctarget2;
   by year month;
run;
```

# Table 16.25 SAS Data Set Work.Mthsum2 (first five observations)

| Obs | SaleMon | RevCargo | Month | Year |
|---|---|---|---|---|
| 1 | APR1997 | $380,804,120.20 | Apr | 1997 |
| 2 | AUG1997 | $196,639,501.10 | Aug | 1997 |
| 3 | DEC1997 | $196,504,413.00 | Dec | 1997 |
| 4 | FEB1997 | $177,671,530.40 | Feb | 1997 |
| 5 | JAN1997 | $171,520,869.10 | Jan | 1997 |

# Table 16.26 SAS Data Set Work.Ctarget2 (first five observations)

| Obs | Year | Month | Ctarget1 |
|---|---|---|---|
| 1 | 1997 | Apr | 260386468 |