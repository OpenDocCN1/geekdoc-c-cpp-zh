Now we give a method for finding $A^{-1}$ whose formula is defined completely in terms of determinants.

# **Definition 2.18** Let $A = [a_{ij}]$ and define $a'_{ij} = (-1)^{i+j}|A_{ij}|$. Set $A' = [a'_{ij}]$. The adjoint of $A$, written $\text{adj}(A) = (A')^T$.

# **Example 2.44** Consider the matrix $A = \begin{bmatrix} 1 & 2 & 3 \\ 3 & 2 & 1 \\ 1 & 3 & 2 \end{bmatrix}$. Then

$a'_{11} = (-1)^{1+1} \begin{vmatrix} 2 & 1 \\ 3 & 2 \end{vmatrix} = 1, \quad a'_{12} = (-1)^{1+2} \begin{vmatrix} 3 & 1 \\ 1 & 2 \end{vmatrix} = -5, \text{ etc.}$

These computations above yield

```
$A' = \begin{bmatrix} 1 & -5 & 7 \\ 5 & -1 & -1 \\ -4 & 4 & -4 \end{bmatrix} \quad \text{and so} \quad \text{adj}(A) = \begin{bmatrix} 1 & 5 & -4 \\ -5 & -1 & 8 \\ 7 & -1 & -4 \end{bmatrix}$.
```

Now, we prove the result which justifies the method we seek for finding the inverse of a matrix.

# **Theorem 2.24** For any square matrix $A$, $\text{adj}(A) \cdot A = |A|I = A \cdot \text{adj}(A)$.

# **Proof 2.28** Set $\text{adj}(A) = [c_{ij}]$ and fix an $i$ and an $j$ with $1 \le i, j \le n$. Let $B$ be the matrix obtained by replacing the $j$th row of $A$ by its $i$th row. Let's name the entries of $B = [b_{ij}]$. Notice that when $i \neq j$, $B$ has two identical rows and $A = B$ when $i = j$. Hence,

```
$|B| = \begin{cases} |A|, & \text{if } i = j \\ 0, & \text{if } i \neq j \end{cases}$.
```

Let's compute $|B|$ in another way, by expanding on row $j$:

```
$|B| = \sum_{k=1}^n (-1)^{j+k} b_{jk} |B_{jk}| = \sum_{j=1}^n (-1)^{j+k} a_{ik} |A_{jk}| = \sum_{j=1}^n a_{ik} a'_{jk}$.
```

Equating our two computations of $|B|$ yields

```
$\sum_{j=1}^n a_{ik} a'_{jk} = \begin{cases} |A|, & \text{if } i = j \\ 0, & \text{if } i \neq j \end{cases}$.
```

Using this last statement gives