considerably less time. In MATLAB the “flops” command yields the total number of flops done so far.

It can be shown that computing the inverse of a typical \( n \times n \) matrix \( A \) can require \( 2n^3 - 3n^2 + n \) flops and multiplying an \( n \times 1 \) vector by \( A^{-1} \) can require an additional \( 2n^2 \) flops. Hence, solving the system \( AX = B \) using inverses can require \( 2n^3 - n^2 + n \) flops. Note that

```
\( 2n^3 - n^2 + n = 2n^3 \left( 1 - \frac{1}{n} + \frac{1}{n^2} \right) \)
```

For large \( n \), the quantity in the parentheses on the right is very close to 1. Hence, for large \( n \), solving a system using inverses takes roughly \( 2n^3 \) flops.

On the other hand, it was seen in Exercise 1.89 on page 69 that solving \( AX = B \) using row reduction can require \( 2n^3/3 + 5n^2/2 - 7n/6 \) flops, that, from similar reasoning, is roughly \( 2n^3/3 \) for large \( n \). Hence, solving a large system using inverses typically takes roughly three times as long as solving the same system using row reduction.

This does not mean that inverses are useless for large systems. It often happens that we want to solve the system \( AX = B \) for a fixed matrix \( A \) but several different \( B \). If we will need to use four or more different \( B \)s, then computing \( A^{-1} \) might be more efficient since doing four row reductions would require around \( \frac{4}{3}(2n^3) \) flops, whereas using inverses would require

```
\( (2n^3 - 3n^2 + n) + 4(2n^2) = 2n^3 + 5n^2 + n \)
```

flops, which is still around \( 2n^3 \) for large \( n \). However, in the next section we will describe a technique (“LU factorization”) for dealing with multiple \( B \)’s that is often faster and more accurate than computing \( A^{-1} \).

Incidentally, it is quite remarkable that the number of flops required to compute \( A^{-1} \) is only around three times the number required to solve \( AX = B \), since computing \( A^{-1} \) requires solving the \( n \) systems \( AX = I_j \), where \( I_j \) is the \( j \)th column of the identity matrix. What saves us is that each of these \( n \) systems has the same coefficient matrix so the algebraic operations on the left sides of the equations only get done once. We are also aided by the fact that the identity matrix is a **sparse** matrix, implying that most of its entries are 0.

# **True-False Questions:** Justify your answers.

3.21 The following matrix is invertible:

| 1 | 2 | -1 | 4 |
|---|---|---|---|
| 2 | 2 | 2 | 2 |
| 1 | 2 | 1 | 0 |
| 4 | 6 | 2 | 6 |