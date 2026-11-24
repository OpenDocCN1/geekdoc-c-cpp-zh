```
Enter row number 3 of first matrix
7 8 9
Enter row number 4 of first matrix
10 20 30
Enter row number 1 of second matrix
40 50
Enter row number 2 of second matrix
60 70
Enter row number 3 of second matrix
80 90
Elements of Product matrix are:
P[0][0]=400
P[0][1]=460
P[1][0][1]=940
P[1][1][1]=1090
P[2][0][1]=1480
P[2][1][1]=1720
P[3][0][1]=4000
P[3][1][1]=4600
```

Let us confirm the correctness of the results manually.

```
A =
[ 1 2 3 ]
[ 4 5 6 ]
[ 7 8 9 ]
[ 10 20 30 ]
```

```
B =
[ 40 50 ]
[ 60 70 ]
[ 80 90 ]
```

```
P [0] [0] = [1x40 + 2x60 + 3x80]
= 400
P [0] [1] = [1x50 + 2x70 + 3x90]
= 460
P [3] [1] = [10x50 + 2x70 + 3x90]
= 4600
```

Thus, the generalized program for matrix multiplication works correctly.

# DESIGNATED INITIALIZERS

The ANSI/ISO standard issued in the year 1990 permitted assignment of values to array elements directly as given in the following program.

```
// Example E8x8
#include<stdio.h>
int main()
{
 int i;
```