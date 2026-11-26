# Syntax: FACT (numeric-value)

numeric-value is a numeric variable or expression that resolves to an integer that is greater than or equal to 0.

# Examples

| Function | Returns |
|---|---|
| FACT(4) | 24 |
| FACT(0) | 1 |
| FACT(20) | 2.432902E18 |

# Program 8.7: Creating a table of integers and factorials

```
**Primary function: FACT;
data factorial;
 do n = 1 to 12;
  Factorial_n = fact(n);
  output;
 end;
 format Factorial_n comma12.;
run;

title "Listing of data set FACTORIAL";
proc print data=factorial noobs;
run;
```

| n | Factorial_n |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | 120 |
| 6 | 720 |
| 7 | 5,040 |
| 8 | 40,320 |
| 9 | 362,880 |
| 10 | 3,628,800 |
| 11 | 39,916,800 |
| 12 | 479,001,600 |