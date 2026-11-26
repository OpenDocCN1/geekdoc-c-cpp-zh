# Examples

For these examples, X = 5, Y = ., Z = 7, X1 = 1, X2 = 2,
X3 = 3, X4 = .

| Function | Returns |
| :--- | :--- |
| SUM(X,Y,Z) | 12 |
| SUM(OF X1-X4) | 6 |
| SUM(10,20,. ,30,40,50) | 150 |
| SUM(0,Y,X4) | 0 |

# Program 7.3: Computing a mean, median, and sum of eight variables, only
if there are at least six non-missing values

```
***Primary functions: N, MEAN, MEDIAN, SUM;

data score;
   input #1 (Item1-Item8) (1.);
   if n(of Item1-Item8) ge 6 then do;
      Mean = mean(of Item1-Item8);
      Median = median(of Item1-Item8);
      Sum = sum(of Item1-Item8);
   end;

datalines;
12345678
1.3.5678
1....5678
1.....5678
. . . . . . . .

title "Listing of SCORE";
proc print data=score noobs;
run;
```

# Explanation

The combination of the N function with several of the descriptive statistics functions is
particularly useful. Since the MEAN, MEDIAN, and SUM functions ignore missing values,
you may want to use the N function to determine if there is a minimum number of values
before you do your calculations. In the preceding program, the mean, median, and sum are
computed only if the number of non-missing values is six or more. A listing of the resulting
data set follows. Notice that the mean, median, and sum have missing values in the third
observation.