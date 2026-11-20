```
for (i = 0; i <= 5 ; i++)
{
    printf ( "\n%d\%(\%2f(\%2f\%(\%2f(\%3f ", i+1, a[ i ], b[ i ],
    angle[ i ], area[ i ] ) ;
}
printf ( "\n\nLargest Triangular Area = %3f:", largest ) ;
printf ( "\n\na = %2f\tb = %2f\ttangle = %2f", a [ plot ], b [ plot ],
angle[ plot ] ) ;
return 0 ;
}
```

(h) For the following set of n data points (x, y), compute the correlation coefficient r, given by

$r = \frac{\sum xy - \sum x \sum y}{\sqrt{[n \sum x^2 - (\sum x)^2][n \sum y^2 - (\sum y)^2]}}$

| x | y |
|---|---|
| 34.22 | 102.43 |
| 39.87 | 100.93 |
| 41.85 | 97.43 |
| 43.23 | 97.81 |
| 40.06 | 98.32 |
| 53.29 | 98.32 |
| 53.29 | 100.07 |
| 54.14 | 97.08 |
| 49.12 | 91.59 |
| 40.71 | 94.85 |
| 55.15 | 94.65 |

Program:

```
/* Calculation corelation coefficient */
# include <stdio.h>
# include <math.h>
int main()
{
    int n = 11, i, j ;
    float x[ 11 ] = { 34.22, 39.87, 41.85, 43.23, 40.06, 53.29, 53.29,
    54.14, 49.12, 40.71, 55.15 } ;
    float y[ 11 ] = { 102.43, 100.93, 97.43, 97.81, 98.32, 98.32,
```