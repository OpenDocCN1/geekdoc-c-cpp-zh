# TABLE 7.1 Important Objects/Variables in Code7A and Their Descriptions

| Variable | Type | Description |
| :--- | :--- | :--- |
| N | constant | Number of maximum points |
| n | int | Number of points |
| p[i].x | int | Coordinate x of the point |
| p[i].y | int | Coordinate y of the point |
| q[i] | int | Selected point for convex hull |
| bCompute | CButton | Button for generating random points |
| bResult | CButton | Button for computing convex hull |
| bClear | CButton | Button to clear the points |

![](bbox=[0.156, 0.343, 0.843, 0.722])

# FIGURE 7.8 Organization of Code7A.

The following codes are the listings for Code7A:

```
//Code 7A.h
#include <afxwin.h>
#include <math.h>
#define N 100
#define R 100
```