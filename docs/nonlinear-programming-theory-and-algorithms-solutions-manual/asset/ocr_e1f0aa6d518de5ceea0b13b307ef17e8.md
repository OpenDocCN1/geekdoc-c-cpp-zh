This follows since the cycle time is \(\frac{Q_j + S_j}{d_j}\), and so over some \(T\) days, the number of cycles is \(\frac{T d_j}{Q_j + S_j}\). Moreover, for each cycle, the fixed setup cost is \(k_j\), the variable production cost is \(c_j Q_j\), the lost sales cost is \(\ell_j S_j\), the profit (negative cost) is \(P Q_j\), and the inventory carrying cost is \(\frac{h_j}{2} Q_j (\frac{Q_j}{d_j})\). This yields the above total cost function on a daily basis.

# 1.4 Notation:

+   - \(x_j\): production in period \(j, j=1, ..., n\)
+   - \(d_j\): demand in period \(j, j=1, ..., n\)
+   - \(I_j\): inventory at the end of period \(j, j=0, 1, ..., n\).

The production scheduling problem is to:

```
Minimize \(\sum_{j=1}^n [f(x_j) + c I_{j-1}]\)
subject to
\(x_j - d_j + I_{j-1} = I_j\) for \(j=1, ..., n\)
\(I_j \le K\) for \(j=1, ..., n-1\)
\(I_n = 0\)
\(x_j \ge 0, I_j \ge 0\) for \(j=1, ..., n-1\).
```

1.6 Let \(X\) denote the set of feasible portfolios. The task is to find an \(x^* \in X\) such that there does not exist an \(\bar{x} \in X\) for which \(\bar{c}^t \bar{x} \ge c^t x^*\) and \(\bar{x}^t V \bar{x} \le x^{*t} V x^*\), with at least one inequality strict. One way to find efficient portfolios is to solve:
Maximize \(\{\mu_1 c^t x - \mu_2 x^t V x : x \in X\}\)
for different values of \((\mu_1, \mu_2) > 0\) such that \(\mu_1 + \mu_2 = 1\).

1.10 Let \(x\) and \(p\) denote the demand and production levels, respectively, and let \(Z\) denote a standard normal random variable. Then we need \(p\) to be such that \(P(p < x - S) \le 0.01\), which by the continuity of the normal random variable is equivalent to \(P(x \ge p + S) \le 0.01\). Therefore, \(p\) must satisfy