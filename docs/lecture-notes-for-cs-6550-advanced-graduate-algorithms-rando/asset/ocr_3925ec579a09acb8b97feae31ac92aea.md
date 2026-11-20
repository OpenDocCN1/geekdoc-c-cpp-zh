For each \( j \in \{1, ..., m\} \), let \( k_j \) denote the number of literals in clause \( C_j \). Applying the above observation to each \( k_j \), the expected number of satisfied clauses is given by

```
\(\mathbb{E}[W] = \mathbb{E}\left[\sum_{j=1}^m W_j\right] = \sum_{j=1}^m \mathbb{E}[W_j] \ge \sum_{j=1}^m \beta_{k_j} z_j^* \ge \left(1 - \frac{1}{e}\right) \sum_{j=1}^m z_j^* \ge \left(1 - \frac{1}{e}\right) \sum_{j=1}^m z_j^*,\)
```

where we have used Equation 8.1 to obtain the final inequality. However, \(\sum_{j=1}^m z_j^*\) is the maximum number of satisfied clauses in the MAX-SAT instance. This implies that Algorithm 2 is a \((1 - 1/e)\)-approximation for MAX-SAT.

# 8.1.5 A Third Algorithm

We have presented two algorithms for approximating MAX-SAT. On classes of size \( k \), Algorithm 1 gives a \((1 - 2^{-k})\)-approximation, while Algorithm 2 yields a \(\beta_k = 1 - (1 - \frac{1}{k})^k\)-approximation. Thus, we have the following approximation factors for MAX-kSAT:

| k | Simple | LP | max | avg |
|---|---|---|---|---|
| 1 | 1/2 | 1 | 1 | 3/4 |
| 2 | 3/4 | 3/4 | 3/4 | 3/4 |
| 3 | 7/8 | 19/27 | 7/8 | > 3/4 |
| \(\ge\) 4 | | | \(1 - 2^{-k}\) | |

To obtain the best results, we may as well choose the best of the two algorithms. This idea was proposed by Goemans and Williamson [1].

```
Algorithm 3: Best of Two
input : MAX-SAT instance f with n variables x1, ..., xn and m clauses C1, ..., Cm
output: T/F assignment for each xi
1 Run Algorithm 1 to get assignments x1^1, ..., xn^1;
2 Run Algorithm 2 to get assignments x1^2, ..., xn^2;
3 Output the assignment that maximizes the number of satisfied clauses;
```

# Theorem 8.9 Algorithm 3 is a 3/4-approximation algorithm for MAX-SAT.

Proof: Let \( m_1 \) denote the expected number of satisfied clauses by Algorithm 1, \( m_2 \) denote the expected number of satisfied clauses by Algorithm 2, and \( m^* \) denote the optimal number of satisfied clauses. Also, let \( \hat{y}_j^*, \hat{z}_j^* \) denote the optimal solution to the LP relaxation, and, for each integer \( k \ge 1 \), let \( S_k \) be the set of clauses with exactly \( k \) literals.

Since \( 0 \le \hat{z}_j^* \le 1 \),

```
\(m_1 = \sum_{k=1}^\infty \sum_{C_j \in S_k} (1 - 2^{-k}) \ge \sum_{k=1}^\infty \sum_{C_j \in S_k} (1 - 2^{-k}) \hat{z}_j^*\)
```

and

```
\(m_2 \ge \sum_{k=1}^\infty \sum_{C_j \in S_k} \left(1 - \left(1 - \frac{1}{k}\right)^k\right) \hat{z}_j^*.\)
```

Notice that

```
\((1 - 2^{-1}) + \left(1 - \left(1 - \frac{1}{1}\right)^1\right) = (1 - 2^{-2}) + \left(1 - \left(1 - \frac{1}{2}\right)^2\right) = \frac{3}{2}\)
```