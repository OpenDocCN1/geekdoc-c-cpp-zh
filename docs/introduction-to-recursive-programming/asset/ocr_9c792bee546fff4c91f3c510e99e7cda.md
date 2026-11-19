+   3. If $a > b^k$, then, solving the geometric series:

```
T(n) = cn^{\log_g a} + dn^k \frac{(\frac{n}{b^k})^{\log_g a} - 1}{(\frac{n}{b^k}) - 1}
= cn^{\log_g a} + dn^k \frac{n^{\log_g a} - 1}{n - 1}
= (c + \frac{d}{K}) n^{\log_g a} - \frac{d}{K} n^k,
```

where $K = a/b^k - 1$ is a constant. Finally, since $a > b^k$ implies that $\log_g a > k$, we have:

```
T(n) \in \Theta(n^{\log_g a}).
```

# 3.3.1.3 Additional examples

A recurrence relation that captures the runtime of Listings 1.2 and 2.4 could be:

```
T(n) = \begin{cases} 1 & \text{if } n = 1, \\ 2T(n/2) + 1 & \text{if } n > 1, \end{cases} \quad (3.30)
```

where we have made the assumptions that multiplicative constants are equal to 1, and that the size of the subproblems is exactly half of the original problem's. The recurrence relations $T(n/2)$ times two since the algorithm needs to invoke itself twice in the recursive cases, with different arguments in each call. In addition, it adds the constant 1 since the results of the subproblems need to be added and returned by the method. Lastly, for simplicity, we do not need to specify a base case for $n = 2$. These assumptions will not affect the runtime's order of growth.

The recurrence relation can be solved through the expansion method as follows:

```
T(n) = 2T(n/2) + 1
= 2[2T(n/4) + 1] + 1 = 4T(n/4) + 2 + 1
= 4[2T(n/8) + 1] + 2 + 1 = 8T(n/8) + 4 + 2 + 1
= 8[2T(n/16) + 1] + 4 + 2 + 1 = 16T(n/16) + 8 + 4 + 2 + 1
\vdots
= 2^i T(n/2^i) + \sum_{j=0}^{i-1} 2^j = 2^i T(n/2^i) + 2^i - 1.
```