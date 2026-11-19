positive integer. If at least m + 1 of the x-coordinates of the points are distinct, then there exists a unique polynomial of degree m, $a_0 + a_1 x + \cdots + a_m x^m$ which best fits the points. The coefficients of this polynomial are given by

```
\(\begin{bmatrix} a_0 \\ a_1 \\ \vdots \\ a_m \end{bmatrix} = (A^T A)^{-1} A^T Y,\)
```

where

```
\(A = \begin{bmatrix} 1 & x_1 & \cdots & x_1^m \\ 1 & x_2 & \cdots & x_2^m \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_n & \cdots & x_n^m \end{bmatrix} \text{ and } Y = \begin{bmatrix} y_0 \\ y_1 \\ \vdots \\ y_m \end{bmatrix}.\)
```

**Proof 5.23.** Theorem 5.14 assures us that such a polynomial exists, so the proof entails showing the uniqueness of this polynomial under the condition that at least m + 1 of the x-coordinates of the points are distinct. To show uniqueness, by Theorem 5.7, it is enough to show that A has linearly independent columns. Set $A = [c_0 \ c_1 \ \cdots \ c_m]$ as columns. Therefore we need to prove

**Claim:** If at least m + 1 of the x-coordinates of the points are distinct, then $c_0, c_1, \dots, c_m$ are linearly independent.

We will prove the contrapositive statement, namely if $c_0, c_1, \dots, c_m$ are linearly dependent, then at most m of the x-coordinates of the points are distinct. So suppose that $c_0, c_1, \dots, c_m$ are linearly dependent. Then there exist $b_0, b_1, \dots, b_m \in \mathbb{R}$ not all zero such that $b_0 c_0 + b_1 c_1 + \cdots + b_m c_m = 0$. In expanded notation we have

```
\(\begin{bmatrix} b_0 + b_1 x_1 + \cdots + b_m x_1^m \\ b_0 + b_1 x_2 + \cdots + b_m x_2^m \\ \vdots \\ b_0 + b_1 x_n + \cdots + b_m x_n^m \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ \vdots \\ 0 \end{bmatrix}.\)
```

Equating the entries gives

```
\(b_0 + b_1 x_1 + \cdots + b_m x_1^m = 0\)
\(b_0 + b_1 x_2 + \cdots + b_m x_2^m = 0\)
\(\vdots\)
\(b_0 + b_1 x_n + \cdots + b_m x_n^m = 0\)
```

which means that $x_1, x_2, \dots, x_n$ are roots of the polynomial $g(x) = b_0 + b_1 x + \cdots + b_m x^m$. Now since the degree of g is at most m, this implies (by a basic fact about polynomials) that g has at most m distinct roots. Hence, at most m of the x-coordinates of the points are distinct.