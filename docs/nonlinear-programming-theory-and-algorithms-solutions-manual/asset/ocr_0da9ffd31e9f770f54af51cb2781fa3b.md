# CHAPTER 11:
LINEAR COMPLEMENTARY PROBLEM, AND QUADRATIC, SEPARABLE, FRACTIONAL, AND GEOMETRIC PROGRAMMING

11.1. a. The KKT system for the given LP is as follows:

-u + A'v = -c
Ax = b
u'x = 0, x >= 0, u >= 0.

b. The KKT system for the problem given in Part (b) is as follows:

2u_1 - u_2 - u_3 = 1
3u_1 + 2u_2 - u_4 = 3
2x_1 + 3x_2 + y_1 = 6
-x_1 + 2x_2 + y_2 = 2,
x_1 u_3 = 0, x_2 u_4 = 0, u_1 y_1 = 0, u_2 y_2 = 0
x_1 >= 0, x_2 >= 0, y_1 >= 0, y_2 >= 0, u_i >= 0 for i = 1, 2, 3, 4.

Let w = [u_3 u_4 y_1 y_2]^T, z = [x_1 x_2 u_1 u_2]^T, q = [-1 -3 6 2]^T,
and M = [[0 0 2 -1], [0 0 3 2], [-2 -3 0 0], [1 -2 0 0]].

Then the KKT system can be rewritten as the following linear complementarity problem: w - Mz = q, w >= 0, z >= 0, w'z = 0.

The complementary pivoting algorithm then proceeds as follows:

| | w1 | w2 | w3 | w4 | z1 | z2 | z3 | z4 | z0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| w1 | 1 | 0 | 0 | 0 | 0 | 0 | -2 | 1 | -1 | -1 |
| w2 | 0 | 1 | 0 | 0 | 0 | 0 | -3 | -2 | (-1) | -3 |
| w3 | 0 | 0 | 1 | 0 | 2 | 3 | 0 | 0 | -1 | 6 |
| w4 | 0 | 0 | 0 | 1 | -1 | 2 | 0 | 0 | -1 | 2 |