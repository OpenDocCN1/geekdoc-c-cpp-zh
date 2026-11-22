Thus, for every iteration of the middle loop, the number of multiplications is

```
1 + [n - 2 + 1] + 1 = 1 + n  (9.20)
```

The total multiplications for the first pass through the outer loop is therefore obtained by multiplying Eq. (9.19) by (9.20) to give $[n - 1][1 + n]$. In like fashion, the number of subtractions is computed as $(n - 1)(n)$.

Similar reasoning can be used to estimate the flops for the subsequent iterations of the outer loop. These can be summarized as

| Outer Loop k | Middle Loop i | Addition/Subtraction flops | Multiplication/Division flops |
| :--- | :--- | :--- | :--- |
| 1 | 2, n | $(n - 1)[n]$ | $(n - 1)[n + 1]$ |
| 2 | 3, n | $(n - 2)[n - 1]$ | $(n - 2)[n]$ |
| . | . | . | . |
| . | . | . | . |
| k | k + 1, n | $(n - k)[n - 1 - k]$ | $(n - k)[n + 2 - k]$ |
| . | . | . | . |
| . | . | . | . |
| n - 1 | n, n | (1)[2] | (1) [3] |

Therefore, the total addition/subtraction flops for elimination can be computed as

```
\sum_{k=1}^{n-1} (n-k)(n+1-k) = \sum_{k=1}^{n-1} [n(n+1) - k(2n+1) + k^2]
```

or

```
n(n+1) \sum_{k=1}^{n-1} 1 - (2n+1) \sum_{k=1}^{n-1} k + \sum_{k=1}^{n-1} k^2
```

Applying some of the relationships from Eq. (9.18) yields

```
[n^3 + O(n)] - [n^3 + O(n^2)] + [\frac{1}{3}n^3 + O(n^2)] = \frac{n^3}{3} + O(n)  (9.21)
```

A similar analysis for the multiplication/division flops yields

```
[n^3 + O(n^2)] - [n^3 + O(n)] + [\frac{1}{3}n^3 + O(n^2)] = \frac{n^3}{3} + O(n^2)  (9.22)
```

Summing these results gives

```
\frac{2n^3}{3} + O(n^2)
```

Thus, the total number of flops is equal to $2n^3/3$ plus an additional component proportional to terms of order $n^2$ and lower. The result is written in this way because as $n$ gets large, the $O(n^2)$ and lower terms become negligible. We are therefore justified in concluding that for large $n$, the effort involved in forward elimination converges on $2n^3/3$.

Because only a single loop is used, back substitution is much simpler to evaluate. The number of addition/subtraction flops is equal to $n(n - 1)/2$. Because of the extra division