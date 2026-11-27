To explain this, suppose that

```
$$ A = \begin{bmatrix} 1 & 2 & 1 \\ 1 & 3 & 4 \\ 2 & 7 & 8 \end{bmatrix} \quad (3.24) $$
```

The general system we wish to solve is, then,

```
x_1 + 2x_2 + x_3 = y_1
x_1 + 3x_2 + 4x_3 = y_2
2x_1 + 7x_2 + 8x_3 = y_3
```

As in Section 3.3, we describe this system with the double matrix

```
$$ \begin{bmatrix} 1 & 2 & 1 \\ 1 & 3 & 4 \\ 2 & 7 & 8 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad (3.25) $$
```

where the $3 \times 3$ matrix on the left is the matrix of coefficients for the $x_i$ and the one on the right is the matrix of coefficients for the $y_i$. We reduce this double matrix until the $3 \times 3$ matrix on the left is in echelon form:

```
$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 0 & 3 & 6 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ -2 & 0 & 1 \end{bmatrix} \quad \begin{matrix} R_2 \rightarrow R_2 - R_1 \\ R_3 \rightarrow R_3 - 2R_1 \end{matrix} \quad (3.26) $$
```

```
$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & -3 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 1 & -3 & 1 \end{bmatrix} \quad R_3 \rightarrow R_3 - 3R_2 \quad (3.27) $$
```

Let $U$ be the $3 \times 3$ matrix on the left of this double matrix and let $B$ be the one on the right. As explained in Section 3.3, the system $AX = Y$ is equivalent to the system $UX = BY$. Thus, for example, to solve

```
x_1 + 2x_2 + x_3 = 1
x_1 + 3x_2 + 4x_3 = 2
2x_1 + 7x_2 + 8x_3 = 3
```

we compute $B[1, 2, 3]^t = [1, 1, -2]^t$ and solve

```
x_1 + 2x_2 + x_3 = 1
x_2 + 3x_3 = 1
-3x_3 = -2
```

by back substitution, finding $x_3 = \frac{2}{3}, x_2 = -1, \text{and } x_1 = \frac{7}{3}$.