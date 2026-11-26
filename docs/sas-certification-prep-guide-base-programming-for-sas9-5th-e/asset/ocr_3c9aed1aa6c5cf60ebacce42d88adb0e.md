# Figure 8.1 BY Group for Dept

| N | Dept | Yearly | Payroll | FIRST.Dept | LAST.Dept |
|---|---|---|---|---|---|
| 1 | ADM10 | 40710.0 | 40710.0 | 1 | 0 |
| 2 | ADM10 | 41040.0 | 81750.0 | 0 | 0 |
| 3 | ADM10 | 82350.0 | 164100.0 | 0 | 0 |
| 4 | ADM10 | 27300.0 | 191400.0 | 0 | 0 |
| 5 | ADM10 | 70929.6 | 262329.6 | 0 | 1 |
| 6 | ADM20 | 54270.0 | 54270.0 | 1 | 0 |
| 7 | ADM20 | 35520.0 | 89790.0 | 0 | 0 |
| 8 | ADM20 | 63120.0 | 152910.0 | 0 | 0 |
| 9 | ADM20 | 18870.0 | 171780.0 | 0 | 1 |
| 10 | ADM30 | 45830.4 | 45830.4 | 1 | 0 |
| 11 | ADM30 | 21759.6 | 67590.0 | 0 | 1 |
| 12 | CAM10 | 82270.8 | 82270.8 | 1 | 0 |
| 13 | CAM10 | 48549.6 | 130820.4 | 0 | 0 |
| 14 | CAM10 | 108885.6 | 239706.0 | 0 | 1 |
| 15 | CAM20 | 53766.0 | 53766.0 | 1 | 1 |

When you print the new data set, you can now list and sum the annual payroll by department.

```
proc print data=work.budget noobs;
   sum payroll;
   format payroll dollar12.2;
run;
```

# Output 8.3 PROC PRINT Output of Work.Budget: Sum of Payroll

| Dept | Payroll |
|---|---|
| ADM10 | $262,329.60 |
| ADM20 | $171,780.00 |
| ADM30 | $67,590.00 |
| CAM10 | $239,706.00 |
| CAM20 | $53,766.00 |
| | **$795,171.60** |

# Example: Grouping Observations Using Multiple BY Variables

Suppose you now want to compute the annual payroll by job type for each manager. In the following example, you specify two BY variables, Manager and JobType, creating