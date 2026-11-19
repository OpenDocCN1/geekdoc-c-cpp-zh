```
T(a + bx + cx^2) = (5a - 6b - 6c) + (-a + 4b + 2c)x + (3a - 6b - 4c)x^2.
```

We will find the characteristic polynomial, values and spaces. First we take $ST = (1, x, x^2)$ and compute $[T]_{ST}$. Since

```
T(1) = 5 - x + 3x^2, \quad T(x) = -6 + 4x - 6x^2, \quad T(x^2) = -6 + 2x - 4x^2,
```

we have that

```
[T]_{ST} = \begin{bmatrix} 5 & -6 & -6 \\ -1 & 4 & 2 \\ 3 & -6 & -4 \end{bmatrix}.
```

Call this matrix $A$. This is the same matrix as in the previous example. We computed the characteristic polynomial to be $p_A(t) = -(t-2)^2(t-1)$. Therefore, the eigenvalues of $T$ are 1 and 2.

Now we compute $E_1$, the eigenspace for $T$ with respect to $\lambda = 1$. As we stated in the discussion above we need to solve the homogeneous system $(A - \lambda I)X = 0$ for $\lambda = 1$. This amounts to replacing $\lambda$ by 1 in the matrix $A - \lambda I$ and row-reducing (we can omit the column of zeros in the augmented matrix, since they will remain zero). Hence,

```
\begin{bmatrix} 5-(1) & -6 & -6 \\ -1 & 4-(1) & 2 \\ 3 & -6 & -4-(1) \end{bmatrix} = \begin{bmatrix} 4 & -6 & -6 \\ -1 & 3 & 2 \\ 3 & -6 & -5 \end{bmatrix}.
```

This matrix reduces to

```
\begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 1/3 \\ 0 & 0 & 0 \end{bmatrix}.
```

Thus, the solutions to the homogeneous system satisfy the relations $a - c = 0$ and $b + (1/3)c = 0$. Solving for the pivots yields $a = c$ and $b = -(1/3)c$. Therefore,

```
E_1 = \{ c - (1/3)cx + cx^2 \mid c \in F \}.
```

A basis for this subspace consists of one vector, $1 - (1/3)x + x^2$. For the reader's reassurance we compute

```
T(1 - (1/3)x + x^2) =
```

```
[5(1) - 6(-1/3) - 6(1)] + [(-1) + 4(-1/3) + 2(1)]x + [3(1) - 6(-1/3) - 4(1)]x^2 =
```