# Examples

| Function | Returns |
|---|---|
| ROUND(1.2) | 1 |
| ROUND(1.8) | 2 |
| ROUND(3.14159, .01) | 3.14 |
| ROUND(23.1, 5) | 25 |
| ROUND(-1.2) | -1 |

# Program 6.4: Rounding students' grades several ways

```
**Primary function: ROUND;
**Other function: MEAN;

data scores;
   input ID Test1-Test3;
   Test_ave = mean(of Test1-Test3);
   Round_one = round(Test_ave);
   Round_tenth = round(Test_ave,.1);
   Round_two = round(Test_ave,2);
datalines;
1 100 95 95
2 78 79 88
;
title "Listing of Data Set SCORES";
proc print data=scores noobs;
   id ID;
   var Test_ave Round;
run;
```

# Explanation

This program demonstrates several variations on the ROUND function. The first line using the ROUND function does not include the optional second argument, so the value is rounded to the nearest integer. The next line rounds the test average to the nearest tenth. Finally, the third use of the ROUND function rounds the test average to the nearest two points. The following listing shows the results of the different round-off units: