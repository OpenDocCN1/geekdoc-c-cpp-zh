For example

```
[[2 3 0] [1 0 -1]] + [[1 2 1] [0 5 1]] = [[3 5 1] [1 5 0]]
```

Addition of matrices of different sizes is not defined.

What if, instead of totals for each division and each product, we wanted two-year averages? We would simply multiply each entry of T = P + Q by 1/2. The notation for this is 1/2 T. Specifically,

```
1/2 T = [[11.20 05.60 06.20 23.00] [09.05 06.50 05.40 20.95] [14.20 06.05 04.95 25.20] [09.85 07.05 05.75 22.65] [44.30 25.20 22.30 91.80]]
```

In general, if c is a number and A = [a_ij] is an m x n matrix, we define

```
cA = c[a_ij] = [ca_ij] = [a_ij]c = Ac (1.1)
```

Hence,

```
2 [[2 3 0] [1 0 -1]] = [[4 6 0] [2 0 -2]] = [[2 3 0] [1 0 -1]] 2
```

There is also a notion of subtraction of m x n matrices. In general, if A and B are m x n matrices, then we define A - B to be the m x n matrix defined by the formula

```
A - B = [a_ij] - [b_ij] = [a_ij - b_ij]
```

Thus,

```
[[3 5 1] [1 5 0]] - [[1 2 1] [0 5 1]] = [[2 3 0] [1 0 -1]]
```

In linear algebra, the terms scalar and number mean essentially the same thing. Thus, multiplying a matrix by a real number is often called scalar multiplication.

# The Space R^n

We may think of a 2 x 1 column vector X = [x y] as representing the point in the plane with coordinates (x, y) as in Figure 1.1. We may also think of X as representing