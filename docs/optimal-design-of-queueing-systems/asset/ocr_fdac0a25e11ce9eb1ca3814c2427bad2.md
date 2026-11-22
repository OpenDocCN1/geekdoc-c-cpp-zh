![](bbox=[0.15, 0.08, 0.85, 0.38])

Figure 6.4 Illustration of Sequential Discrete-Time Algorithm

Combining these inequalities leads to

```
\epsilon_k \le \frac{G(\lambda^{k-1}) - G(0)}{s_k}
< \frac{G(\lambda^{k-1}) - G(0)}{U'(\lambda^k)/\lambda^k}
\le \frac{G(\lambda^n) - G(0)}{U'(\lambda^n)/\lambda^n}
```

so that

```
\sum_{k=1}^n \epsilon_k < n \left( \frac{\lambda^n(G(\lambda^n) - G(0))}{U'(\lambda^n)} \right) .
```

Hence, $\sum_{k=1}^n \epsilon_k < \lambda^n$ if

```
\frac{U'(\lambda^n)}{G(\lambda^n) - G(0)} > n .
```

Since $U'(\lambda)$ increases and $G(\lambda) - G(0)$ decreases as $\lambda \to 0$, we can ensure that this inequality holds if we choose $\lambda^n$ sufficiently small.

Now let $\lambda > 0$ be arbitrary. In order for the algorithm to reach $\lambda$ from $\lambda^0$, it must first reach $\lambda^n = \lambda_0 + \sum_{k=1}^n \epsilon_k$. We have just shown that by choosing $\lambda^n$ sufficiently small (which is equivalent to choosing $\lambda_0$ sufficiently small), this will take (at least) $n$ iterations. Therefore, it will take at least $n$ iterations to reach $\lambda$ from $\lambda^0$.