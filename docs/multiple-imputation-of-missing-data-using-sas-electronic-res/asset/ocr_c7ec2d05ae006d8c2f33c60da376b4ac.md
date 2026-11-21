model.

```
proc contents data=houseprice3;
run;
```

# Output 3.12: Partial Output from Contents Listing of Houseprice3 Data Set

| # | Variable | Type | Len | Label |
|---|---|---|---|---|
| 2 | bedrm | Num | 8 | Number of Bedrooms |
| 3 | price | Num | 8 | Price of Home |
| 1 | sqfeet | Num | 8 | Square Footage of Home |

Output 3.12 consists of selected output from PROC CONTENTS and indicates that all variables are type=numeric with a length of 8.

We next use PROC MI without imputation (NIMPUTE=0) to examine the missing data pattern.

```
proc mi data=houseprice3 simple nimp=0;
run;
```

# Output 3.13: PROC MI without Imputations—Missing Data Patterns and Simple Statistics

| Group | sqfeet | bedrm | price | Freq | Percent | sqfeet | bedrm | price |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | X | X | X | 17 | 60.71 | 1532.647059 | 2.882353 | 85974 |
| 2 | X | X | . | 7 | 25.00 | 1229.285714 | 3.142857 | . |
| 3 | . | X | X | 4 | 14.29 | . | 3.250000 | 83980 |