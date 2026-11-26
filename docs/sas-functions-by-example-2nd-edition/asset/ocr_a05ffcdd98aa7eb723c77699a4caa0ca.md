# Function: SQRT

Purpose: To take the square root of a value.

Syntax: SQRT (numeric-value)

numeric-value is a numeric variable or expression greater than or equal to zero.

# Examples

| Function | Returns |
|---|---|
| SQRT (16) | 4 |
| SQRT (-4) | missing value |

# Program 8.5: Program to compute and print out a table of integers and square roots

```
**Primary function: SQRT;
options ps=15; /* So the panels will display in PROC REPORT */
data square_root;
   do n = 1 to 40;
      Square_root = sqrt(n);
      Output;
   end;
run;

title "Table of Integers and Square Roots";
proc report data=square_root nowd panels=99;
   columns n Square_root;
   define n / display width=3 format=3.0;
   define Square_root /'Square Root' width=7 format=7.6;
run;
```

# Explanation

This very straightforward program uses a DO loop to generate the integers from 1 to 40. The SQRT function computes the square root of each integer, and the OUTPUT statement writes an observation to the SAS data set. In this example, PROC REPORT was used so that the PANELS option could be used. This option creates telephone-book style output. If the