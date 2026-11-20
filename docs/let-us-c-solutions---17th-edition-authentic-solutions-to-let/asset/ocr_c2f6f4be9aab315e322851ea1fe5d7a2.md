```
sxy = sxy + x[i] * y[i]; /* Summation of X Y */
sy = sy + y[i]; /* Summation of Y */
sxs = sxs + x[i] * x[i]; /* Summation of square X */
}
```

```
printf("\n\n%c X = %.2f\n", 228, sx);
printf("%c Y = %.2f\n", 228, sy);
printf("%c XY = %.2f\n", 228, sxy);
printf("%c X*X = %.2f\n", 228, sxs);
```

```
r1 = (n * sxy - sx * sy);
r2 = ((n * sxs) - (sx * sx));
b = r1 / r2;
```

```
printf("\n\nr1 = %f\n", r1);
printf("r2 = %f\n", r2);
printf("Value of b = %f\n", b);
```

```
mx = sx / n; /* mean of x */
my = sy / n; /* mean of y */
a = my - b * mx;
```

```
printf("Value of a = %f\n", a);
printf("Equation of the line is : Y = %.2f* X %+.2f \n", b, a);
return 0;
}
```

(j) The X and Y coordinates of 10 different points are entered through the keyboard. Write a program to find the distance of last point from the first point (sum of distances between consecutive points).

```
Program:
/* Distance between two points */
```

```
#include <stdio.h>
```