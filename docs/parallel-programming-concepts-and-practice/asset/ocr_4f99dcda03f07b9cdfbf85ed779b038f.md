![](bbox=[0.146, 0.108, 0.895, 0.305])

FIGURE 1.5 Weak scalability analysis: speedup and efficiency of our parallel summation algorithm for adding \( n = 1024 \times p \) numbers on \( p \) PEs (\( p \) ranging from 1 to 512).

# THE GENERAL CASE AND THE COMPUTATION-TO-COMMUNICATION RATIO

In general, let \( \alpha > 0 \) be the time needed to perform a single addition and \( \beta > 0 \) be the time to communicate a stack of numbers. Note that we have previously chosen \( \alpha = 1 \) and \( \beta = 3 \). Then the general formula for the runtime is given by

```
\( T_{\alpha, \beta}(2^q, 2^k) = \beta q + \alpha(2^{k-q} - 1) + \beta q + \alpha q = 2\beta q + \alpha(2^{k-q} - 1 + q) \quad . \quad (1.5) \)
```

The speedup is defined as quotient of the sequential and the parallel runtime:

```
\( S_{\alpha, \beta}(2^q, 2^k) = \frac{T_{\alpha, \beta}(2^0, 2^k)}{T_{\alpha, \beta}(2^q, 2^k)} = \frac{\alpha(2^k - 1)}{2\beta q + \alpha(2^{k-q} - 1 + q)} \quad . \quad (1.6) \)
```

For our example we define the *computation-to-communication ratio* as \( \gamma = \frac{\alpha}{\beta} \). The speedup then tends to zero if we compute the limit \( \gamma \to 0 \) for \( q > 0 \):

```
\( S_{\gamma}(2^q, 2^k) = \frac{\gamma(2^k - 1)}{2q + \gamma(2^{k-q} - 1 + q)} \text{ and } \lim_{\gamma \to 0} S_{\gamma}(2^q, 2^k) = 0 \quad . \quad (1.7) \)
```

The first derivative of \( S_{\gamma}(2^q, 2^k) \) with respect to \( \gamma \) for fixed \( q \) and \( k \) is always positive, i.e. the speedup is monotonically decreasing if we increase the communication time (reduce the value of \( \gamma \)). Let \( k > q > 0 \), \( A(k) = 2^k - 1 > 0 \), and \( B(q, k) = 2^{k-q} - 1 + q > 0 \); then we can simply apply the quotient rule:

```
\( \frac{d}{d\gamma} S_{\gamma}(2^q, 2^k) = \frac{d}{d\gamma} \frac{\gamma A(k)}{2q + \gamma B(q, k)} = \frac{2q A(k)}{(2q + \gamma B(q, k))^2} > 0 \quad . \quad (1.8) \)
```

As a result, decreasing the computation-to-communication ratio is decreasing the speedup independent of the number of used compute units \( p = 2^q > 1 \) - an observation that is true for the majority of parallel algorithms. The speedup \( S_{\gamma}(2^q, 2^k) \) interpreted as function of \( q \) exhibits a local maximum at