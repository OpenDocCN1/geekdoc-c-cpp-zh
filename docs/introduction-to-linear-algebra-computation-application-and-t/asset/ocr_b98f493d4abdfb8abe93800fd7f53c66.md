Now we solve the system $RX = Q^T B$, i.e.

```
\begin{cases} \sqrt{3}x + (1/\sqrt{3})y + (1/\sqrt{3})z = 2/\sqrt{3} \\ (2\sqrt{6}/3)y - (2/\sqrt{6})z = -10/\sqrt{6} \\ \sqrt{2}z = \sqrt{2} \end{cases}
```

or equivalently (although this step is not necessary),

```
\begin{cases} 3x + y + z = 2 \\ 2y - z = -5 \\ z = 1 \end{cases}
```

Back substituting, we have $y = (z-5)/2 = -2$ and $x = (2-y-z)/3 = 1$. Hence, the solution to the original system is $(1, -2, 1)$.

We can also nearly compute the determinant with the QR factorization, for if $A = QR$, then $|A| = |Q||R| = \pm|R|$ where $|R|$ can be obtained by multiplying together its diagonal entries. Hence, we can obtain the absolute value of the determinant of a matrix.

# Example 5.18 Consider again the matrix $A$ from Example 5.15 with $QR$ factorization

```
$Q = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix}$ and $R = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix}$
```

Then $|A| = |R| = \pm(\sqrt{3})(2\sqrt{6}/3)(\sqrt{2}) = \pm 4$. Indeed, one can compute that $|A| = -4$.

We can use the QR factorization to find the inverse of a matrix. Indeed, if $A = QR$, then $A^{-1} = R^{-1}Q^{-1} = R^{-1}Q^T$. Therefore, we are reduced to finding the inverse of $R$ which is an easier problem since it is upper triangular, thus making the Gaussian elimination quicker.

# Example 5.19 Consider again the matrix $A$ from Example 5.15 with $QR$ factorization

```
$Q = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix}$ and $R = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix}$
```

To find $R^{-1}$ we row reduce