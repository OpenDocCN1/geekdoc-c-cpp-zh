Here is the result that states this more formally:

# **Theorem 3.1** In permutation testing, if two test statistics $T_1$ and $T_2$ are related by a strictly increasing function, $T_1(\mathbf{X}^*) = f(T_2(\mathbf{X}^*))$ where $\mathbf{X}^*$ is any permutation resample of the original data $\mathbf{x}$, they yield exactly the same P-values, for both the exhaustive and resampling versions of permutation testing.

**Proof** For simplicity, we consider only a one-sided (greater) test. Let $\mathbf{X}^*$ be any permutation resample. Then,

```
$p_1 = P(T_2(\mathbf{X}^*) \ge T_2(\mathbf{x}))$
$= P(f(T_2(\mathbf{X})) \ge f(T_2(\mathbf{x})))$ \quad since $f$ is strictly increasing
$= P(T_1(\mathbf{X}^*) \ge T_1(\mathbf{x}))$ \quad by hypothesis.
```

Furthermore, in the sample implementation, exactly the same permutation resamples have $T_2(\mathbf{x}^*) \ge T_2(\mathbf{x})$ as have $T_1(\mathbf{x}^*) \ge T_1(\mathbf{x})$, so counting the number or fraction of samples that exceed the observed statistic yields the same results.

# **Remark** One subtle point is that the transformation need to be strictly monotone only for the observed data, not for all possible sets of data. For example, in the mice example, we used $p = P(\bar{X}_1 - \bar{X}_2 \ge \bar{x}_1 - \bar{x}_2)$. Let $T_1 = \bar{X} = \bar{X}_1 - \bar{X}_2$ denote the mean difference and let $T_2 = \bar{X}_1$ denote the mean of just the treatment group. Let $S_1 = 3\bar{X}_1$ and $S_2 = 3\bar{X}_2$ be the sums in the two samples, and $S = S_1 + S_2 = 136$ the overall sum, this is the same for every resample (it is the sum of the same data, albeit in a different order), so we can rewrite

```
$\bar{X}_2 = \frac{S_2}{3} = \frac{S - S_1}{3} = \frac{136}{3} - \bar{X}_1$
```

and

```
$\bar{X}_1 - \bar{X}_2 = 2\bar{X}_1 - \frac{136}{3}$.
```

Hence, the transformation is $f(T_2) = 2T_2 - 136/3$. This is linear in $T_2$ and hence monotone (increasing). For these data, it is true that $\bar{X}_1 - \bar{X}_2 \ge 4.67$ if and only if $\bar{X}_1 \ge 25$, but that is not true for every possible set of data.
In other words, the transformation may depend on the original data: $T_1(\mathbf{X}^*) = f(T_2(\mathbf{X}^*); \mathbf{x})$.

# **Add One to both Numerator and Denominator** When computing the $P$-value in the sampling implementation, we add one to both numerator and denominator. This