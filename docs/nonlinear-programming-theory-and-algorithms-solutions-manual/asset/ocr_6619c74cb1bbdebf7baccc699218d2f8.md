\(\neq 0\). But then, by (2), we must have \(x'Hx > 0\) since the matrix \(H\) is positive definite over the nullspace of \(A\). This contradicts the foregoing statement that \(x'Hx = 0\). Therefore, the given matrix is nonsingular. \(\square\)

b. The KKT system for Problem QP is given by

```
Hx + A'v = -c (3)
Ax = b. (4)
```

This is of the form

```
\begin{bmatrix} H & A' \\ A & 0 \end{bmatrix} \begin{bmatrix} x \\ v \end{bmatrix} = \begin{bmatrix} -c \\ b \end{bmatrix}.
```

and therefore yields a unique solution by Part (a).

c. Consider the KKT system (3) – (4). Since the matrix \(H\) is positive definite and thus nonsingular, then Equation (3) yields \(x = -H^{-1}(c + A'v)\). To compute \(v\), we substitute this expression for \(x\) into Equation (4) to obtain \(AH^{-1}A'v = -(AH^{-1}c + b)\). Since \(H\) is positive definite and \(A\) has full row rank, \(AH^{-1}A'\) is also positive definite and thus nonsingular. This gives \(v = -(AH^{-1}A')^{-1}(AH^{-1}c + b)\). Therefore,

```
x = -H^{-1}c + H^{-1}A'(AH^{-1}A')^{-1}(AH^{-1}c + b).
```

Because the KKT conditions are necessary and sufficient for QP, this yields the unique optimal solution to QP.

11.19 a. Let \(x = x_k + d\). Then

```
c'x + \frac{1}{2}x'Hx = c'd + \frac{1}{2}d'Hd + x'_kHd + c'x_k + \frac{1}{2}x'_kHx_k, (1)
```

and for each \(i \in W_k\), we have

```
A'_ix - b_i = A'_ix_k + A'_id - b_i = A'_id. (2)
```