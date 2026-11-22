![](bbox=[0.22, 0.08, 0.78, 0.38])

Figure 1.6 Arrival Control to Parallel Queues: Parametric Socially Optimal Solution

and hence

\(\lambda_1^*(\lambda) = \mu_1 - \frac{\sqrt{\mu_1}}{\sqrt{\mu_i}}(\mu_1 - \lambda) = \lambda.\)

But it follows from (1.30) that \(\mu_1^{-1} \le \alpha \le \mu_2^{-1}\) if and only if \(0 \le \lambda \le \mu_1 - \sqrt{\mu_1 \mu_2}\).

Summarizing, for \(r_1 := 0 \le \lambda \le r_2 := \lambda^* : = \mu_1 - \sqrt{\mu_1 \mu_2}\), we have

\(\lambda_1^*(\lambda) = \lambda,\)
\(\lambda_j^*(\lambda) = 0, j = 2, ..., n.\)

Continuing this argument, we can deduce the general form of the solution for \(\lambda_j^*(\lambda), j = 1, ..., n\). In general, define \(r_k := \sum_{i=1}^k (\mu_i - \sqrt{\mu_i \mu_k}), k = 1, ..., n, r_{n+1} := \sum_{i=1}^n \mu_i\). Then, for \(k = 1, ..., n\), if \(r_k \le \lambda \le r_{k+1}\),

\(\lambda_j^*(\lambda) = \mu_j - \left( \frac{\sqrt{\mu_j}}{\sum_{i=1}^k \sqrt{\mu_i}} \right) \left( \sum_{i=1}^k \mu_i - \lambda \right), j = 1, ..., k,\)
\(= 0, j = k+1, ..., n.\)

Note that each \(\lambda_j^*\) is piecewise linear in \(\lambda\). Figure 1.7 gives a typical illustration. Note that, once \(\lambda_j^*(\lambda)\) is positive, its rate of increase is nonincreasing in \(\lambda\) (thus \(\lambda_j^*(\lambda)\) is concave in \(\lambda \ge r_j\)), and that the rates of increase of the \(\lambda_j^*(\lambda)\) for fixed \(\lambda\) are nondecreasing in \(j\).

# Individually Optimal Allocation

The allocation described above assumes that the allocation of total “demand,” \(\lambda\), to the various facilities is made in accordance with the system-wide