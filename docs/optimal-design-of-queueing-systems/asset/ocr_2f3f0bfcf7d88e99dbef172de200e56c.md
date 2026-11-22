![](bbox=[0.22, 0.08, 0.78, 0.38])

Figure 1.8 Arrival Control to Parallel Queues: Parametric Individually Optimal Solution

by joining facility \(j\) with probability \(a_j := 0\) and facility \(k\) with probability \(a_k := a_k + a_k\), rather than \(a_j = \lambda_j/\lambda\) and \(a_k = \lambda_k/\lambda\), respectively.

In other words, an individually optimal allocation satisfies the following conditions, for \(j = 1, \dots, n\):

```
\(W_j(\lambda_j) = \frac{1}{\mu_j - \lambda_j} = \alpha, \text{ if } \lambda_j > 0 ; \quad (1.31)\)

\(W_j(\lambda_j) = \frac{1}{\mu_j} \ge \alpha, \text{ if } \lambda_j = 0 ; \quad (1.32)\)
```

for some \(\alpha > 0\) such that \(\sum_{j=1}^n \lambda_j = \lambda\).

We would like to compare such an allocation, denoted \(\lambda_j^*(\alpha)\), or \(\lambda_j^0(\lambda)\), to the socially optimal allocation, \(\lambda_j^*(\alpha)\), or \(\lambda_j^0(\lambda)\). First observe from (1.31) and (1.28) that an individually optimal allocation equates _average costs_, \(1/(\mu_j - \lambda_j)\) (internal effects), whereas a socially optimal allocation equates _marginal costs_, \(\mu_j/(\mu_j - \lambda_j)^2 = 1/(\mu_j - \lambda_j) + \lambda_j/(\mu_j - \lambda_j)^2\) (internal plus external effects), at all open facilities \(j\).

In terms of \(\alpha\), the individually optimal allocation can be written as

```
\(\lambda_j^*(\alpha) = (\mu_j - 1/\alpha)^+, \quad j = 1, \dots, n .\)
```

Figure 1.8 illustrates the behavior of \(\lambda_j^*(\alpha)\), assuming \(\mu_1 \ge \mu_2 \ge \cdots \ge \mu_n\). Now \(\alpha\) must be chosen so that \(\sum_{j=1}^n \lambda_j^*(\alpha) = \lambda\), in order to find \(\lambda_j^*(\alpha)\), \(j = 1, \dots, n\). This can be done in the same way as for socially optimal allocations. (The details are left to the reader.) In general, define \(s_k := \sum_{i=1}^k (\mu_i - \mu_k)\), \(k = 1, \dots, n\), \(s_{n+1} := \sum_{i=1}^n \mu_i\). Then the individually optimal allocation is as