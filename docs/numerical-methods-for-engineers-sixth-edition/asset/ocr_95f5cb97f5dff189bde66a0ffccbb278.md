problem contexts. They offer computational advantages because only half the storage is needed and, in most cases, only half the computation time is required for their solution.

One of the most popular approaches involves Cholesky decomposition. This algorithm is based on the fact that a symmetric matrix can be decomposed, as in

```
[A] = [L][L]^T
```

That is, the resulting triangular factors are the transpose of each other.

The terms of Eq. (11.2) can be multiplied out and set equal to each other. The result can be expressed simply by recurrence relations. For the kth row,

```
l_{ki} = \frac{a_{ki} - \sum_{j=1}^{i-1} l_{kj} l_{ij}}{l_{ii}} \quad \text{for } i = 1, 2, ..., k-1
```

and

```
l_{kk} = \sqrt{a_{kk} - \sum_{j=1}^{k-1} l_{kj}^2}
```

# EXAMPLE 11.2 Cholesky Decomposition

Problem Statement. Apply Cholesky decomposition to the symmetric matrix

```
[A] = \begin{bmatrix} 6 & 15 & 55 \\ 15 & 55 & 225 \\ 55 & 225 & 979 \end{bmatrix}
```

Solution. For the first row (k = 1), Eq. (11.3) is skipped and Eq. (11.4) is employed to compute.

```
l_{11} = \sqrt{a_{11}} = \sqrt{6} = 2.4495
```

For the second row (k = 2), Eq. (11.3) gives

```
l_{21} = \frac{a_{21}}{l_{11}} = \frac{15}{2.4495} = 6.1237
```

and Eq. (11.4) yields

```
l_{22} = \sqrt{a_{22} - l_{21}^2} = \sqrt{55 - (6.1237)^2} = 4.1833
```

For the third row (k = 3), Eq. (11.3) gives (i = 1)

```
l_{31} = \frac{a_{31}}{l_{11}} = \frac{55}{2.4495} = 22.454
```

and (i = 2)

```
l_{32} = \frac{a_{32} - l_{21}l_{31}}{l_{22}} = \frac{225 - 6.1237(22.454)}{4.1833} = 20.917
```