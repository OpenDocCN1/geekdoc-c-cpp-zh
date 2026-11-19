Example 3.39 Select from $[1, 0, 1], [1, 1, 0], [3, 1, 2] \in \mathbb{R}^3$ necessary generators which form its span. Form the matrix

```
\begin{bmatrix} 1 & 1 & 3 \\ 0 & 1 & 1 \\ 1 & 0 & 2 \end{bmatrix}
```

which reduces to

```
\begin{bmatrix} 1 & 1 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix}
```

At this point we know the pivots and we therefore choose $[1, 0, 1], [1, 1, 0]$ as the necessary generators of the span.

# EXERCISES

+   1. For each of the following vector spaces $V$ containing a set of vectors $X$ and a vector $v$ (all listed below),

+   i. Find necessary generators for span(X).

+   ii. Give a nice description of span(X).

+   iii. Use part ii to decide whether or not $v \in \text{span}(X)$. 

+   a. $V = \mathbb{R}^3, X = \{[1, 1, 1], [-1, 1, 0], [1, 3, 2]\}, v = [2, 4, 3]$

+   b. $V = \mathbb{R}^4, X = \{[1, 1, 0, 1], [2, 1, 0, 0], [1, -1, 0, -3]\}, v = [3, 1, 0, -1]$

+   c. $V = M_{22}, X = \left\{ \begin{bmatrix} 2 & 2 \\ -1 & 3 \end{bmatrix}, \begin{bmatrix} -1 & 2 \\ 1 & -2 \end{bmatrix}, \begin{bmatrix} 1 & -2 \\ 1 & 0 \end{bmatrix} \right\}, v = \begin{bmatrix} 1 & -2 \\ 2 & 3 \end{bmatrix}$

+   d. $V = M_{22}, X = \left\{ \begin{bmatrix} 1 & 2 \\ 0 & -1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ -1 & 2 \end{bmatrix}, \begin{bmatrix} 1 & 5 \\ -3 & 5 \end{bmatrix} \right\}, v = \begin{bmatrix} 1 & -2 \\ 4 & -1 \end{bmatrix}$

+   e. $V = M_{22}, X = \left\{ \begin{bmatrix} -1 & -1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ 2 & 3 \end{bmatrix}, \begin{bmatrix} 4 & 0 \\ -2 & 1 \end{bmatrix}, \begin{bmatrix} 3 & -1 \\ 0 & -4 \end{bmatrix} \right\}, v = \begin{bmatrix} 2 & 3 \\ -1 & 1 \end{bmatrix}$

+   f. $V = M_{22}, X = \left\{ \begin{bmatrix} 1 & 0 \\ -1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}, \begin{bmatrix} -1 & -3 \\ -2 & 3 \end{bmatrix} \right\}, v = \begin{bmatrix} 2 & 3 \\ 1 & 2 \end{bmatrix}$

+   g. $V = M_{22}, X = \left\{ \begin{bmatrix} 2 & 3 \\ 4 & 5 \end{bmatrix}, \begin{bmatrix} 1 & -1 \\ 1 & -1 \end{bmatrix}, \begin{bmatrix} 5 & 5 \\ 9 & 9 \end{bmatrix} \right\}, v = \begin{bmatrix} 2 & 3 \\ 4 & -5 \end{bmatrix}$