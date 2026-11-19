# Sections 8.7-8.8

**8.17 (Locate the largest element) Write the following function that finds the location of the largest element in a two-dimensional array.

```
void LocateLargest(const double a[][4], int location[])
```

The location is stored in a one-dimensional array location that contains two elements. These two elements indicate the row and column indices of the largest element in the two-dimensional array. Write a test program that prompts the user to enter a 3 x 4 two-dimensional array and displays the location of the largest element in the array. Here is a sample run:

![](bbox=[0.26, 0.275, 0.89, 0.37])

*8.18 (Algebra: 3 x 3 matrix inverse) The inverse of a square matrix A is denoted A^-1, such that A x A^-1 = I, where I is the identity matrix with all 1s on the diagonal and 0 on all other cells.

For example, the inverse of matrix [1 2 1; 2 3 1; 4 5 3] is [-2 0.5 0.5; 1 0.5 -0.5; 1 -1.5 0.5], i.e.,

```
[1 2 1]   [-2  0.5  0.5]   [1 0 0]
[2 3 1] x [ 1  0.5 -0.5] = [0 1 0]
[4 5 3]   [ 1 -1.5  0.5]   [0 0 1]
```

The inverse of a 3 x 3 matrix A = [a11 a12 a13; a21 a22 a23; a31 a32 a33] can be obtained using the following formula if |A| != 0:

```
A^-1 = 1/|A| * [ a22a33 - a23a32   a13a32 - a12a33   a12a23 - a13a22 ]
             [ a23a31 - a21a33   a11a33 - a13a31   a13a21 - a11a23 ]
             [ a21a32 - a22a31   a12a31 - a11a32   a11a22 - a12a21 ]
```

```
|A| = |a11 a12 a13|  = a11a22a33 + a31a12a23 + a13a21a32
      |a21 a22 a23|  - a13a22a31 - a11a23a32 - a33a21a12
      |a31 a32 a33|
```

Implement the following function to obtain an inverse of the matrix:

```
void inverse(const double A[][3], double inverseOfA[][3])
```