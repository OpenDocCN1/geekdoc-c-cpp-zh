Notice that the index variable Month is also stored in the data set. In most cases, the index variable is needed only for processing the DO loop and can be dropped from the data set.

# Using Explicit OUTPUT Statements

To create an observation for each iteration of the DO loop, place an OUTPUT statement inside the loop. By default, every DATA step contains an implicit OUTPUT statement at the end of the step. But placing an explicit OUTPUT statement in a DATA step overrides automatic output, causing SAS to add an observation to the data set only when the explicit OUTPUT statement is executed.

The previous example created one observation because it used automatic output at the end of the DATA step. In the following example, the OUTPUT statement overrides automatic output, so the DATA step writes 20 observations.

```
data work.earn;
   Value=2000;
   do Year=1 to 20;
      Interest=value * .075;
      value+interest;
      output;
   end;
run;
proc print data=work.earn;
run;
```

# Figure 11.2 HTML Output: OUTPUT Statement Inside Each DO Loop (partial output)

| Obs | Value | Interest |
|---|---|---|
| 1 | 2150.00 | 150.000 |
| 2 | 2311.25 | 161.250 |
| 3 | 2484.59 | 173.344 |
| 4 | 2670.94 | 186.345 |
| 5 | 2871.26 | 200.320 |
| ... more observations ... | | |
| 15 | 5917.75 | 412.867 |
| 16 | 6361.59 | 443.832 |
| 17 | 6838.71 | 477.119 |
| 18 | 7351.61 | 512.903 |
| 19 | 7902.98 | 551.371 |
| 20 | 8495.70 | 592.723 |

# Decrementing DO Loops

You can decrement a DO loop's index variable by specifying a negative value for the BY clause. For example, the specification in this iterative DO statement decreases the index