Let's examine the amount and pattern of missing data using both PROC PRINT and PROC MI (with the NIMPUTE=0 option).

```
proc print data=sample noobs;
run;
```

# Output 3.4: List Output from PROC PRINT

| id | heartbest | age |
|---|---|---|
| 1 | 32 | 66 |
| 2 | 99 | 68 |
| 3 | 47 | 62 |
| 4 | 43 | 93 |
| 5 | 24 | 100 |
| 6 | 86 | 58 |
| 7 | 40 | . |
| 8 | 67 | 39 |
| 9 | 26 | . |
| 10 | 46 | 20 |
| 11 | 47 | 58 |
| 12 | 83 | 93 |
| 13 | 41 | . |
| 14 | 55 | 57 |
| 15 | 51 | 97 |
| 16 | 77 | 80 |
| 17 | 80 | 82 |
| 18 | 63 | 38 |
| 19 | 59 | 26 |
| 20 | 57 | 57 |

Output 3.4 shows that both variables, ID and HEARTBEAT, have fully observed data while AGE has missing data for 3 of the 20 records. Given the small size of the data set, it is easy to examine the missing data pattern visually and determine that this is a monotone missing data pattern with 15% missing data on AGE. Alternatively, we can use PROC MI with the NIMPUTE=0 option to conveniently obtain information on missing data amounts and patterns (without actually imputing any data at this point).