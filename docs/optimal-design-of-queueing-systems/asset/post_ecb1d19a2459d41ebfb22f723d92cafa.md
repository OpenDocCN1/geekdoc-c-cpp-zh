
## 4.5.2.3 Discrete-Time Dynamic Algorithm: Equivalence to Power Maximization

Here we remark that, with respect to local stability of the class-optimal equilibrium, the net-benefit-maximization model has an equivalent counterpart under the power criterion (cf. Section 2.5 of Chapter 2), which has been extensively studied in the telecommunications literature. For the multiclass model, the (generalized) power for class \( i \) takes the form

\( P_i(\lambda) := \frac{\lambda_i^{\alpha_i}}{W(\lambda)}, \)

\( i \in M \), with (as usual) \( \lambda = \sum_{k \in M} \lambda_k \). Under the power criterion, the objective of the manager of class \( i \) is to choose \( \lambda_i \ge 0 \) to maximize \( P_i(\lambda) \), for given values of \( \lambda_k, k \neq i \). Here, the parameter \( \alpha_i > 0 \) is a weighting factor that may be used by the manager of class \( i \) to achieve a desired trade-off between throughput and average waiting time.

For an M/M/1 queueing system with service rate \( \mu \), we have

\(\begin{aligned} P_i(\lambda) &= \lambda_i^{\alpha_i}(\mu - \lambda) \\ &= \lambda_i^{\alpha_i}(\mu_i - \lambda_i), \end{aligned}\)

where \( \lambda = \sum_{k \in M} \lambda_k \) and \( \mu_i = \mu - \sum_{k \neq i} \lambda_k \). The manager for class \( i \) chooses \( \lambda_i \) to maximize \( P_i(\lambda) \) for given \( \lambda_k, k \neq i \) - equivalently, for given \( \mu_i \). This problem takes the same form as the single-class power maximization problem considered in Section 2.5.1 of Chapter 2. The necessary condition for \( \lambda_i \) to maximize \( P_i(\lambda) \) for given \( \mu_i \) is

\( \frac{\partial}{\partial \lambda_i} P(\lambda) = \lambda_i^{\alpha_i - 1} (\alpha_i (\mu_i - \lambda_i) - \lambda_i) = 0, \)

which has the unique solution,

\( \lambda_i = \left( \frac{\alpha_i}{\alpha_i + 1} \right) \mu_i. \) (4.75)

In a class-optimal solution under the power criterion, this relation must hold simultaneously for all \( i \in M \). Since \( \mu_i = \mu - \sum_{k \neq i} \lambda_k \), we have the following system of linear equations:

\( \lambda_i + \left( \frac{\alpha_i}{\alpha_i + 1} \right) \sum_{k \neq i} \lambda_k = \left( \frac{\alpha_i}{\alpha_i + 1} \right) \mu_i, \ i \in M. \)

In matrix-vector terms, this system may be written as \( P\lambda = b \), where

\( P := \begin{pmatrix} 1 & \frac{\alpha_1}{\alpha_1+1} & \cdots & \frac{\alpha_1}{\alpha_1+1} \\ \frac{\alpha_2}{\alpha_2+1} & 1 & \cdots & \frac{\alpha_2}{\alpha_2+1} \\ \vdots & \vdots & \ddots & \vdots \\ \frac{\alpha_m}{\alpha_m+1} & \frac{\alpha_m}{\alpha_m+1} & \cdots & 1 \end{pmatrix} \text{ and } b := \begin{pmatrix} \frac{\alpha_1}{\alpha_1+1} \\ \frac{\alpha_2}{\alpha_2+1} \\ \vdots \\ \frac{\alpha_m}{\alpha_m+1} \end{pmatrix} \mu. \)

Since the system is linear, no linearization in a local neighborhood of the equilibrium need take place. This affords the opportunity to establish global convergence results.

With the substitution, \(\eta_i = \alpha_i/(1+\alpha_i)\), the functional form of the linearized system matrix \(B\) for the net-benefit criterion is the same as the system matrix \(P\) under the power criterion. Using the fact that \(\eta_i = 1 - (1/2)(\alpha_i/(\nu)) \in (\frac{1}{2}, 1)\) for the net-benefit criterion, we see that the above substitution reduces the linearized version of the net-benefit problem to an instance of the power problem with \(\alpha_i = \eta_i/(1-\eta_i) = (\eta_i^{-1}-1)^{-1} > 1\). Since matrix-iterative algorithms (in particular, the standard and relaxed Gauss-Seidel and Jacobi techniques) which solve these systems are simply splittings of the system matrix, the behavior of each system is the same. Thus the global behavior of an \(M/M/1\) system operating under the power criterion with \(\alpha_i > 1\) for all \(i \in M\) is equivalent to the local behavior of an \(M/GI/1\) system operating under the net-benefit criterion with linear waiting costs and fixed rewards. We note here that additional results derived for our net-benefit problem, particularly those developed for the relaxed algorithms, have equivalent counterparts under the power criterion.

## 4.5.2.4 Discrete-Time Dynamic Algorithm: Convergence of the Relaxed Sequential Version

Now we examine the asymptotic behavior of the relaxed sequential algorithm developed in Section 4.5.2.2. Since convergence will depend on the spectral radius of the relaxed Gauss-Seidel matrix \(\overline{G}_\omega\), we appeal to Theorem 3.5 in [194], which establishes that \(\rho(\overline{G}_\omega) \ge |1 - \omega|\). Thus the relaxed sequential algorithm diverges when \(|1 - \omega| \ge 1\), allowing us to restrict attention to the case \(0 < \omega < 2\).

### Theorem 4.7 The relaxed sequential algorithm with \(0 < \omega < 2\) converges locally to the interior Nash equilibrium \(\mathbf{X}^*\) for all \(m \ge 1\).

Proof We extend the proof in Zhang and Douligeris [200] to the relaxed algorithm. The relaxed Gauss-Seidel splitting \(\overline{B} = \overline{M}_\omega - \overline{N}_\omega\) with nonsingular \(\overline{M}_\omega = \Delta^{-1}\mathbf{M}_\omega\) and \(\overline{N}_\omega = \Delta^{-1}\mathbf{N}_\omega\) defines a corresponding relaxed Gauss-Seidel matrix

```
\(\overline{G}_\omega = (\overline{M}_\omega)^{-1} \overline{N}_\omega = (\overline{M}_\omega)^{-1} (\overline{M}_\omega - \overline{B})\)
\(= I - (\overline{M}_\omega)^{-1} \overline{B} = I - (\Delta^{-1} \mathbf{M}_\omega)^{-1} \Delta^{-1} \mathbf{B} = I - (\mathbf{M}_\omega)^{-1} \mathbf{B}\)
\(= (\mathbf{M}_\omega)^{-1} (\mathbf{M}_\omega - \mathbf{B}) = (\mathbf{M}_\omega)^{-1} \mathbf{N}_\omega = \mathbf{G}_\omega\) .
```

Since \(\omega \overline{M}_\omega = \Delta^{-1}(I - \omega J^T)\) is nonsingular and \(\overline{B}\) is symmetric, positive definite for all \(\omega\), \(\rho(\overline{G}_\omega) = \rho(\mathbf{G}_\omega) < 1\) follows from Theorem 3.6 in Varga [194]. Thus we have convergence for all \(m \ge 1\).

## 4.5.3 Socially Optimal Arrival Rates

The social optimization problem now takes the form:

$$
\max_{\{\lambda, \lambda_i, i \in M\}} \mathcal{U}(\boldsymbol{\lambda}) = \sum_{i \in M} \lambda_i (r_i - h_i G_i(\lambda))
$$
s.t. $$
\sum_{i \in M} \lambda_i = \lambda
$$
$$
\lambda_i \ge 0, \quad i \in M
$$

Without loss of generality, we shall again consider the case of two classes: \(M = \{1, 2\}\). In this case the social optimization problem can be written as follows:

$$
\max_{(\lambda, \lambda_1, \lambda_2)} \mathcal{U}(\lambda_1, \lambda_2) = r_1 \lambda_1 - \lambda_1 h_1 G_1(\lambda) + r_2 \lambda_2 - \lambda_2 h_2 G_2(\lambda)
$$
s.t. $$
\lambda_1 + \lambda_2 = \lambda, \quad \lambda_1 \ge 0, \quad \lambda_2 \ge 0.
$$

Suppose that the total flow equals \(\lambda\) under an optimal flow allocation. The locus of all points \((\lambda_1, \lambda_2)\) with this value for the total flow is just the straight line,

\(\lambda_1 + \lambda_2 = \lambda.\)

An optimal flow allocation must therefore solve the following “knapsack” problem:

$$
\max_{(\lambda_1, \lambda_2)} (r_1 - G_1(\lambda))\lambda_1 + (r_2 - G_2(\lambda))\lambda_2
$$
s.t. $$
\lambda_1 + \lambda_2 = \lambda
$$
$$
\lambda_1 \ge 0, \quad \lambda_2 \ge 0.
$$

Since both the objective function and the constraint are linear (recall that \(\lambda\) is fixed), an optimal solution to this problem will lie at an extreme point with either \(\lambda_1\) or \(\lambda_2\) equal to \(\lambda\) and the other variable equal to zero. Therefore, a socially optimal flow allocation will exhibit class dominance.

A further observation is the following. Consider the straight line, \(\lambda_1 + \lambda_2 = \lambda\) where \(\lambda\) is chosen such that

\(r_1 - G_1(\lambda) = r_2 - G_2(\lambda).\) (4.76)

Along this line both the total flow \(\lambda\) and the aggregate net utility, \(\mathcal{U}(\lambda_1, \lambda_2)\), are constant: \(\mathcal{U}(\lambda_1, \lambda_2) = u\). In particular, the two extreme points on this line, \((\lambda, 0)\), and \((0, \lambda)\), share this net utility; that is,

\(\mathcal{U}(\lambda, 0) = \mathcal{U}(0, \lambda) = u.\)

But

$$
\mathcal{U}(\lambda, 0) \le \mathcal{U}(\lambda_1^*, 0), \\
\mathcal{U}(0, \lambda) \le \mathcal{U}(0, \lambda_2^*),
$$
