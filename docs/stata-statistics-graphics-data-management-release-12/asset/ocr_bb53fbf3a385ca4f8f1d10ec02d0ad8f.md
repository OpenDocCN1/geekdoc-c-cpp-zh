# [M-5] norm() — Matrix and vector norms

# Syntax

```
real scalar norm(numeric matrix A)
real scalar norm(numeric matrix A, real scalar p)
```

# Description

norm(A) returns norm(A, 2).

norm(A, p) returns the value of the norm of A for the specified p. The possible values and the meaning of p depend on whether A is a vector or a matrix.

When A is a vector, norm(A, p) returns

```
sum(abs(A) :^ p) ^ (1/p) if 1 <= p < .
max(abs(A)) if p >= .
```

When A is a matrix, returned is

| p | norm(A, p) |
|---|---|
| 0 | sqrt(trace(conj(A)'A)) |
| 1 | max(colsum(abs(A))) |
| 2 | max(svdsv(A)) |
| . | max(rowsum(abs(A))) |

# Remarks

norm(A) and norm(A, p) calculate vector norms and matrix norms. A may be real or complex and need not be square when it is a matrix.

The formulas presented above are not the actual ones used in calculation. In the vector-norm case when 1 <= p < ., the formula is applied to A: /max(abs(A)) and the result then multiplied by max(abs(A)). This prevents numerical overflow. A similar technique is used in calculating the matrix norm for p = 0, and that technique also avoids storage of conj(A)'A.

# Conformability

| | |
|---|---|
| norm(A): | |
| A: | r x c |
| result: | 1 x 1 |
| norm(A, p): | |
| A: | r x c |
| p: | 1 x 1 |
| result: | 1 x 1 |