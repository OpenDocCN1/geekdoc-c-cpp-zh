![](bbox=[0.16, 0.1, 0.82, 0.54])

FIGURE 5.3 cont. (b) Comparison of three algorithms for the calculation of all partial sums. The sequential and cascade method executed in the vector unit are compared with the sequential method executed in the scalar unit. The ratio of vector to scalar speed is \(R_n = 10\).

In order to compute the sequential and cascade partial sum methods in the vector unit we need only calculate the total arithmetic, s, and the number of vector operations, q, for each method. For the sequential sum

```
s = n-1 \quad q = n-1 \quad \tilde{n} = 1. (5.16a)
```

For the cascade partial sum

```
s = \sum_{i=0}^{\log_2 n - 1} (n - 2^i) = n \log_2 n - (n - 1)
q = \log_2 n
\tilde{n} = [n \log_2 n - (n - 1)] / \log_2 n \approx n [1 - (1 / \log_2 n)]. (5.16b)
```

Given the above operations' counts, the formula for the equal performance