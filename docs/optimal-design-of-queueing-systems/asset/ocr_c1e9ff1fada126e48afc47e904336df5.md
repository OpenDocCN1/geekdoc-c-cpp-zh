where $f_j(\rho)$ is a convex, strictly increasing, and differentiable function of $\rho \in [0, 1)$, with $f_j(0) = 0$ and $\lim_{\rho \to 1-} f_j(\rho) = \infty$ and $f_j(\rho) = \infty$ for $\rho \ge 1$.

For a given value of $\mu_j$, let $\lambda_j(\mu_j)$ denote the value of $\lambda_j$ that maximizes the objective function, $B_j(\lambda_j, \mu_j)$, for facility $j$, subject to $0 \le \lambda_j < \mu_j$. Let $\mu_{j0}$ be the unique solution to $r = G_j(0, \mu_j)$. Then for $0 \le \mu_j \le \mu_{j0}$, we have $\lambda_j(\mu_j) = 0$. For $\mu_j > \mu_{j0}$, $\lambda_j(\mu_j)$ maximizes the concave function, $r \cdot \lambda_j - f_j(\lambda_j/\mu_j)$, and is therefore a solution to the optimality condition,
$$r = \left(\frac{1}{\mu_j}\right) f'_j(\lambda_j/\mu_j) \ . \quad (6.82)$$

Let $\psi_j(\mu_j) := B_j(\lambda_j(\mu_j), \mu_j), \mu_j \ge 0$. Then
$$\psi_j(\mu_j) = r \cdot \lambda_j(\mu_j) - f_j(\lambda_j(\mu_j)/\mu_j) - c_j(\mu_j) \ .$$

It follows from Theorem 5.8 that $\psi_j(\mu_j)$ is not concave. Rather, it is a convex function of $\mu_j$ and therefore attains its maximum at a boundary point of the feasible region for $\mu_j$. Hence, the socially optimal pair, $(\lambda_j^*, \mu_j^*)$ for facility $j$ is either $(0, 0)$ or $(\lambda_j(\bar{\mu}_j), \bar{\mu}_j)$. Thus we see that each facility will either be closed or operate at the maximum possible service rate.

Of course, a linear utility function is an extreme case. When the utility function is strictly concave, the optimal solution, $\mu_j^*$, for a particular facility $j$ may lie at an interior point of the feasible region, $[0, \bar{\mu}_j]$, for that facility. However, it may still be the case that there are multiple solutions to the necessary $KKT$ conditions, some of which are relative $minima$, rather than maxima, of the objective function for social optimization.

# 6.3.2.2 Fixed Total Arrival Rate: Facility Dominance

Now consider the social optimization problem in which the total arrival rate $\lambda$ is fixed. The problem now takes the form:
$$
\min_{\{\lambda_j, \mu_j\}} \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))
$$
$$
\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda, \quad (6.83)
$$
$$
0 \le \lambda_j \le \lambda, \quad j \in J \ .
$$

(The addition of the redundant constraints, $\lambda_j \le \lambda$, is without loss of optimality.)

Once more we use a Lagrange multiplier to eliminate the equality constraint on the total arrival rate. Consider the following Lagrangean minimization problem:
$$
\min_{\{\lambda_j, \mu_j\}} \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) - \alpha(\sum_{j \in J} \lambda_j - \lambda) \quad (6.84)
$$
$$
\text{s.t.} \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j, \quad j \in J \ .
$$