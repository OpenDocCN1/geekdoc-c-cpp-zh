# Output 15.2 PROC MEANS Output of Cert.Survey Displays Only Median and Range

| Variable | Median | Range |
|---|---|---|
| Item1 | 4.0000000 | 3.0000000 |
| Item2 | 3.0000000 | 4.0000000 |
| Item3 | 4.0000000 | 1.0000000 |
| Item4 | 3.5000000 | 3.0000000 |
| Item5 | 3.0000000 | 4.0000000 |
| Item6 | 4.0000000 | 3.0000000 |
| Item7 | 3.0000000 | 4.0000000 |
| Item8 | 3.0000000 | 3.0000000 |
| Item9 | 2.5000000 | 3.0000000 |
| Item10 | 3.0000000 | 3.0000000 |
| Item11 | 3.0000000 | 4.0000000 |
| Item12 | 3.0000000 | 1.0000000 |
| Item13 | 3.0000000 | 3.0000000 |
| Item14 | 2.5000000 | 3.0000000 |
| Item15 | 3.0000000 | 4.0000000 |
| Item16 | 2.0000000 | 4.0000000 |
| Item17 | 3.0000000 | 2.0000000 |
| Item18 | 3.0000000 | 3.0000000 |

# Limiting Decimal Places with MAXDEC= Option

By default, PROC MEANS uses the BESTw. format to display numeric values in the report.

When there is no format specification, SAS chooses the format that provides the most information about the value according to the available field width. At times, this can result in unnecessary decimal places, making your output hard to read. To limit decimal places, use the MAXDEC= option in the PROC MEANS statement, and set it equal to the length that you prefer.

Syntax, PROC MEANS statement with MAXDEC= option:

```
PROC MEANS <DATA=SAS-data-set>
<statistic-keyword(s)> MAXDEC=n;
```

n specifies the maximum number of decimal places.

```
proc means data=cert.diabetes min max maxdec=0;
run;
```

# Output 15.3 PROC MEANS Output of Cert.Diabetes with the MAXDEC= Option

| Variable | Minimum | Maximum |
|---|---|---|
| ID | 1128 | 9723 |
| Age | 15 | 63 |
| Height | 61 | 75 |
| Weight | 102 | 240 |
| Pulse | 65 | 100 |
| FastGluc | 152 | 568 |
| PostGluc | 206 | 625 |