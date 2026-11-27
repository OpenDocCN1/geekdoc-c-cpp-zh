![](bbox=[0.313, 0.106, 0.686, 0.296])

FIGURE 1.4 Coordinates in \(\mathbb{R}^3\).

matrix. Since this column represents the total profit for each branch, it is just the sum of the other columns in the profit matrix:

| 11.4 | 5.7 | 6.3 | 23.4 |
| 9.1 | 6.7 | 5.5 | 21.3 |
| 14.3 + | 6.2 + | 5.0 = | 25.5 |
| 10.0 | 7.1 | 5.7 | 22.8 |
| 44.8 | 25.7 | 22.5 | 93.0 |

This last column does not tell us anything we did not already know in that we could have computed the sums ourselves. Thus, while it is useful to have the data explicitly displayed, it is not essential. We say that this data is "dependent on" the data in the other columns. Similarly, the last row of the profit matrix is dependent on the other rows in that it is just their sum.

For another example of dependence, consider the two profit matrices \(Q\) and \(P\) and their average

```
\(A = \frac{1}{2}(Q + P) = \frac{1}{2}Q + \frac{1}{2}P\) (1.3)
```

The matrix \(A\) depends on \(P\) and \(Q\)—once we know \(P\) and \(Q\), we can compute \(A\).

These examples exhibit an especially simple form of dependence. In each case, the matrix we chose to consider as dependent was produced by multiplying the other matrices by scalars and adding. This leads to the following concept.

**Definition 1.3** Let \(S = \{A_1, A_2, \dots, A_k\}\) be a set of elements of \(M(m, n)\). An element \(C\) of \(M(m, n)\) is **linearly dependent on** \(S\) if there are scalars \(b\), such that

```
\(C = b_1A_1 + b_2A_2 + \cdots + b_kA_k\) (1.4)
```

We also say that "\(C\) is a **linear combination** of the \(A_i\)."