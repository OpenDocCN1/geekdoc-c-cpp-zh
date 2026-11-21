Given $D_0$, the distribution of the subset of failed edges is uniform on the whole set of subsets having cardinality $D_0$. For instance, this means that the probability that a line is down given $\{D_0 = k\}$ is $k/M$. To sample according to $\tilde{Y}$, we first sample from $D_0$ and then we choose $D_0$ edges uniformly to be set to state 0, the remaining $M - D_0$ lines being set to state 1.

The precision of the estimator is proportional to the square root of its variance. We have

```
$$V(\tilde{R}) = (1 - R_e)^2 V(\hat{R}_0)$$
```

and

```
$$V(\hat{R}_0) = \frac{R_0(1 - R_0)}{N} = \frac{(R - R_e)(1 - R)}{N(1 - R_e)^2}$$
```

leading to

```
$$V(\tilde{R}) = \frac{(R - R_e)(1 - R)}{N} = V(\hat{R}) - \frac{R_e(1 - R)}{N}$$
```

Due to this last relation, the technique is a variance reduction method, even if, in fact, the effective variance reduction is small since $R$ is usually close to 1; the gain here is in the execution time for a given precision. Let us denote by $E_1 = T_1 \times V_1/N$ the normalized efficiency of the standard Monte Carlo estimator as described before, and by $E_2 = T_2 \times V_2/N$ the normalized efficiency of the variance reduction technique. Basically, $T_1 = N(\tau_s + \tau_e)$ where $\tau_s$ is the time necessary to sample the vector-state $\tilde{X}$ and $\tau_e$ is the time necessary to check if $\Phi(\tilde{X}) = 1$ (in general, a DFS algorithm). Since $V_1 = R(1 - R)/N$ we have $E_1 = (\tau_s + \tau_e)R(1 - R)$. For the variance reduction technique, we have, for $N$ realizations, an execution time equal to $T_2 = N(\tau'_s + \tau_e)$ where $\tau'_s$ is the new sampling execution time, $\tau'_s < \tau_s$ (there is no enough room to develop the analysis further). The variance $V_2$ is given by the expression of $V(\tilde{R})$, which leads to $E_2 = (\tau'_s + \tau_e)/R - R_e)(1 - R)$. Let us look at some numerical examples. For instance, let us come back to the $s_4$ graph having all the elementary reliabilities equal to 0.99 and system reliability of about $4.18 \times 10^{-6}$. We have $c = 4$ and $1 - R_e = 1.06926534 \times 10^{-4}$. The variance reduction method gives a 95%-confidence interval for the unreliability equal to $[4.10 \times 10^{-6}, 4.34 \times 10^{-6}]$ in approx 11 min 30 sec. Recall that a direct implementation of the standard Monte Carlo approach leads to a computing time of about twelve days for a result with similar precision. If we set $r = 0.9999$, the factoring algorithm gives $1 - R = 5.55 \times 10^{-16}$ and the Monte Carlo technique gives, always with confidence level equal to 0.95,