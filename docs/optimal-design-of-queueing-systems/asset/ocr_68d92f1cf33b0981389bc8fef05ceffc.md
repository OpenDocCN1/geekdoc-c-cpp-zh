$\lambda$. Therefore, it suffices to solve the following problem with $\lambda$ as the only decision variable:

$$\max_{\{\lambda \ge 0\}} \hat{\mathcal{U}}(\lambda) := \lambda U'(\lambda) - \lambda G(\lambda) ,$$

and then choose $\delta$ to satisfy

$$\begin{aligned} \delta &\ge U'(\lambda) - G(\lambda) \\ \delta &= \lambda(U'(\lambda) - G(\lambda)), \text{if } \lambda > 0 . \end{aligned}$$

Now if $G(0) \ge U'(0)$, then $G(\lambda) > U'(\lambda)$, for all $\lambda > 0$. In this case the facility-optimal arrival rate, $\lambda^I$, equals zero (along with the individually optimal arrival rate, $\lambda^*$, and the socially optimal arrival rate, $\lambda^*$). On the other hand, if $G(0) < U'(0)$, then the first-order necessary condition for a positive value of $\lambda$ to be optimal for this problem is

$$U'(\lambda) + \lambda U''(\lambda) - G(\lambda) - \lambda G'(\lambda)) = 0 . \tag{2.12}$$

Note that (2.12) may not be sufficient for $\lambda > 0$ to be optimal, since the objective function may not be concave (or even unimodal), because $\lambda U''(\lambda)$ may not be concave.

**Remark 3** Note that the objective function for facility optimization, $\hat{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)$, takes the same form as the objective function for social optimization, but with a modified utility function, $\hat{U}(\lambda) := \lambda U'(\lambda)$. This observation suggests that we can directly apply the results from our analysis of social optimization to the facility optimization problem (at least under the technical assumption that $\lim_{\lambda \to 0} \lambda U'(\lambda) = 0$). A crucial difference, however, is that the modified utility function, $\hat{U}(\lambda)$, need not be concave (as we just observed). Indeed, it need not even nondecreasing (see Section 2.1.3.5). So, to treat the facility optimal problem as a special case of the socially optimal problem, we would first have to extend the formulation and analysis of the latter to allow for utility functions that fail to be concave and nondecreasing. Instead of doing this, however, we prefer to deal directly with the facility optimization problem.

Recall that we allow $U'(0) = \infty$. In this case, $\lambda U'(\lambda)$ is undefined at $\lambda = 0$. However, the only reasonable value for the objective function, $\hat{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)$, to assume at $\lambda = 0$ is zero, since $\lambda = 0$ corresponds to a decision on the part of the facility operator not to operate the facility at all. Indeed, it was to ensure the continuity of the objective function at $\lambda = 0$ that we made the technical assumption above that $\lim_{\lambda \to 0} \lambda U'(\lambda) = 0$. Other limits are possible, however, including $\lim_{\lambda \to 0} \lambda U'(\lambda) = \kappa, 0 < \kappa < \infty$. (We shall consider this situation in detail when we return to the topic of facility optimality in Section 2.3.3.)

Let us briefly consider each of these possibilities in turn.

**Case 1.** Suppose $\lambda U'(\lambda) \to 0$ as $\lambda \to 0$. Then the value of $\lambda$ that maximizes $\hat{\mathcal{U}}(\lambda)$ may be $\lambda = 0$. This will be the case if and only if $\hat{\mathcal{U}}(\lambda) \le 0 = \hat{\mathcal{U}}(0)$ for all $\lambda > 0$ (which is true if and only if $U'(0) \le G(0)$). If this is not the