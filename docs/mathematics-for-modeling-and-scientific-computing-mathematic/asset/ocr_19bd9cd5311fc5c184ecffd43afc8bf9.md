We therefore conclude that

```
X^{(k)} \sim_{k \to \infty} \rho_L^k X^{(0)} \cdot \phi \cdot e.
```

Therefore, the total population

```
\sum_{j=1}^n X^{(k)} \left\{ \begin{array}{l} \text{tends to } X^{(0)} \cdot \phi \sum_{j=1}^n e_j > 0 \text{ if } \rho_L = 1, \\ \text{tends to } +\infty \text{ if } \rho_L > 1, \\ \text{tends to } 0 \text{ if } \rho_L < 1. \end{array} \right.
```

In order to continue the discussion, we consider the following statement:

LEMMA 1.6.- Let A be a matrix whose coefficients are positive or zero, and which we assume to be primitive.

+   (i) If \( z \neq 0 \) has positive or zero coordinates and satisfies \( Az \ge \rho(A)z \), then the coordinates of \( z \) are strictly positive and \( Az = \rho(A)z \).
+   (ii) Let \( B \neq A \) be a matrix whose coefficients satisfy \( B_{ij} \ge A_{ij} \ge 0 \). Then, \( \rho(B) > \rho(A) \).

PROOF.- According to the Perron–Frobenius theorem applied to \( A^T \), we can find a vector \( \phi \) whose coordinates are strictly positive, such that \( A^T \phi = \rho(A)\phi \). We write \( y = Az - \rho(A)z \) whose coordinates are non-negative. If \( y \neq 0 \), we have \( y \cdot \phi > 0 \), which contradicts the fact that

```
y \cdot \phi = (A - \rho(A)I]z \cdot \phi \cdot z = z \cdot (A^T - \rho(A)I]\phi
```

is zero because \( \phi \) is an eigenvector of \( A^T \) associated with \( \rho(A) \).

We thus have \( Az = \rho(A)z \). This implies that \( A^T k z = \rho(A)^k z \), since the vector has strictly positive values for a large enough \( k \) because \( A \) is primitive. Item i) is thus demonstrated. Next, the inequalities \( B_{ij} \ge A_{ij} \ge 0 \) imply \( [B^k]_{ij} \ge [A^k]_{ij} \ge 0 \). Because \( A \) is primitive, \( B \) is also primitive. By the Perron–Frobenius theorem, \( \rho(A) \) is an eigenvector of \( A \) and has an eigenvector \( x \) with strictly positive values. We assume \( |x| = 1 \). For each coordinate, it follows that

```
0 \le \rho(A)^k x_j \le (A^k x)_j \le (B^k x)_j
```

which implies

```
\rho(A)^k \le |A^k x| \le |B^k x| \le \|B^k\|,
```