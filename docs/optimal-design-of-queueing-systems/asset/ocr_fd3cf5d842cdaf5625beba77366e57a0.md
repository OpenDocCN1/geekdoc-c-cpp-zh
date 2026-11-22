Assumption 4 holds, for both nonpreemptive and preemptive-resume queue disciplines. (Hint: Take

```
\(\hat{A} = \{ \lambda : \lambda_k \ge 0, k \in M ; \sum_{k \in M} \lambda_k / \mu_k \le 1 \} .\)
```

Show by induction on \(i = 1, 2, ..., m\), that any feasible \(\lambda\) can be replaced by \(\lambda' \in \hat{A}\) such that \(\sum_{k=1}^i \lambda_k / \mu_k < 1\) and \(B_i(\lambda') \le B_i(\lambda)\).

Thus, as a corollary to Theorem 4.2, we have the following theorem.

**Theorem 4.9** There exists a unique solution to (4.99) and (4.100), hence a unique class-optimal allocation \(\lambda^*\) for the M/GI/1 model with linear waiting costs, for both nonpreemptive and preemptive-resume queue disciplines.

# 4.7.2.2 Further Results for Preemptive-Resume Discipline

For simplicity in what follows we shall assume that \(\delta_i = 0\) for all \(i \in M\). (If not, define a new utility function, \(\tilde{U}_i(\lambda_i) := U_i(\lambda_i) - \lambda_i \delta_i\), and use \(\tilde{U}_i\) instead of \(U_i\).) A salient characteristic of the M/GI/1 model with preemptive-resume priorities is that the waiting time for class \(i\) depends only on the arrival rates of classes \(k = 1, 2, ..., i\). It follows that a class-optimal solution may be found by solving a sequence of one-class optimization problems, in the order \(k = 1, 2, ..., m\).

To see this, start with class 1 and note that the manager of class 1 seeks to choose \(\lambda_1\) to maximize

```
\(\begin{aligned} B_1(\lambda) &= U_1(\lambda_1) - \lambda_1 h_1 W_1(\lambda) \\ &= U_1(\lambda_1) - \lambda_1 h_1 \left( \frac{\lambda_1 \beta_1 / \mu_1^2}{1 - \lambda_1 / \mu_1} + \frac{1}{\mu_1} \right) , \end{aligned}\)
```

where \(\lambda = (\lambda_i, i \in M)\), with \(\lambda_2, ..., \lambda_m\) fixed. But, as can be seen from the above expression, in this case \(B_1(\lambda)\) is independent of \(\lambda_2, ..., \lambda_m\) and takes the form of net benefit in the social optimization problem for a one-class M/GI/1 queue with only customers of class 1. (See Chapter 2.) Thus, \(\lambda_1^*\) is the optimal value of the arrival rate for this problem.

Now with \(\lambda_1 = \lambda_1^*\), the manager of class 2 seeks to maximize

```
\(\begin{aligned} B_2(\lambda) &= U_2(\lambda_2) - \lambda_2 h_2 W_2(\lambda) \\ &= U_2(\lambda_2) - \lambda_2 h_2 \left( \frac{\lambda_1 \beta_1 / \mu_1^2 + \lambda_2 \beta_2 / \mu_2^2}{(1 - \lambda_1 / \mu_1)(1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2)} + \frac{1/\mu_2}{1 - \lambda_1 / \mu_1} \right) \\ &= U_2(\lambda_2) - \lambda_2 \left( \frac{h_2}{1 - \lambda_1 / \mu_1} \right) \left( \frac{\lambda_1 \beta_1 / \mu_1^2 + \lambda_2 \beta_2 / \mu_2^2}{1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2} + \frac{1}{\mu_2} \right) , \end{aligned}\)
```

where \(\lambda = (\lambda_1, \lambda_2, ..., \lambda_m)\), with \(\lambda_3, ..., \lambda_m\) fixed. Here the expression for \(B_2(\lambda)\) is independent of \(\lambda_3, ..., \lambda_m\). Thus the manager for class 2 faces a