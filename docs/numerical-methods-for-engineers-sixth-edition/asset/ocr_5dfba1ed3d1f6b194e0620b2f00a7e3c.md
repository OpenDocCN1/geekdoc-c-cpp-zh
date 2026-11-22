Solution. Equations (27.16) and (27.17) can be used to compute

| n | p, m⁻² | P, kN |
|---|---|---|
| 1 | 1.0472 | 137.078 |
| 2 | 2.0944 | 548.311 |
| 3 | 3.1416 | 1233.701 |
| 4 | 4.1888 | 2193.245 |
| 5 | 5.2360 | 3426.946 |
| 6 | 6.2832 | 4934.802 |
| 7 | 7.3304 | 6716.814 |
| 8 | 8.3776 | 8772.982 |

The critical buckling load is, therefore, 137.078 kN.

Although analytical solutions of the sort obtained above are useful, they are often difficult or impossible to obtain. This is usually true when dealing with complicated systems or those with heterogeneous properties. In such cases, numerical methods of the sort described next are the only practical alternative.

# 27.2.4 The Polynomial Method

Equation (27.11) can be solved numerically by substituting a central finite-divided-difference approximation (Fig. 23.3) for the second derivative to give

```
\(\frac{y_{i+1} - 2y_i + y_{i-1}}{h^2} + p^2 y_i = 0\)
```

which can be expressed as

```
\(y_{i-1} - (2 - h^2 p^2)y_i + y_{i+1} = 0\) (27.18)
```

Writing this equation for a series of nodes along the axis of the column yields a homogeneous system of equations. For example, if the column is divided into five segments (that is, four interior nodes), the result is

```
\(\begin{bmatrix} (2 - h^2 p^2) & -1 & 0 & 0 \\ -1 & (2 - h^2 p^2) & -1 & 0 \\ 0 & -1 & (2 - h^2 p^2) & -1 \\ 0 & 0 & -1 & (2 - h^2 p^2) \end{bmatrix} \begin{Bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \end{Bmatrix} = 0\) (27.19)
```

Expansion of the determinant of the system yields a polynomial, the roots of which are the eigenvalues. This approach, called the polynomial method, is performed in the following example.

# EXAMPLE 27.6 The Polynomial Method

Problem Statement. Employ the polynomial method to determine the eigenvalues for the axially loaded column from Example 27.5 using (a) one, (b) two, (c) three, and (d) four interior nodes.