# Program 8.4: Computing chi-square with Yates' correction, which requires an absolute value

```
***Primary function: ABS;
***Other function: PROBCHI;

data yates;
   input A B C D;
   N = A + B + C + D;
   Yates = ( **abs**(A*D - B*C) - N/2)**2 * N /
           (A+B)*(C+D)*(A+C)*(B+D) ;
   Prob_Yates = 1 - **prochi**(Yates,1);
datalines;
10 20 30 40
2 9 8 5
;
title "listing of data set YATES";
proc print data=yates noobs;
run;
```

# Explanation

The formula for chi-square with Yates' correction takes the absolute value of the numerator, thus requiring the use of the ABS function. Here is the listing:

| A | B | C | D | N | Yates | Prob_Yates |
|---|---|---|---|---|---|---|
| 10 | 20 | 30 | 40 | 100 | 0.44643 | 0.50404 |
| 2 | 9 | 8 | 5 | 24 | 2.99700 | 0.08342 |