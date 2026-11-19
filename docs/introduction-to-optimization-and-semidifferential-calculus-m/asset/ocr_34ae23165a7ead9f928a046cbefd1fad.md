# **Remark 6.3.**

Be cautious, as Figure 4.14 shows, in general

$T_U(x) \subset \text{co } T_U(x) \subseteq T_{\text{co } U}(x).$

This implies that

$C_f(x^*) \supset T_U(x^*) = (\text{co } T_U(x))^* \supseteq T_{\text{co } U}(x)^*.$

So we still get a dual condition $C_f(x^*) \supset (\text{co } T_U(x))^*$ by convexifying $T_U(x)$, but the relation goes in the wrong direction if we try to convexify $U$ since, in general, $C_f(x^*) \not\supset T_{\text{co } U}(x)^*$.

Proof. (i) By Theorem 5.4, $U_1 \subset U_2$ implies $U_2^* \subset U_1^*$ that implies $U_1^{**} \subset U_2^{**}$ that implies $U_1 \subset U_2^{**} = \overline{\text{co } U_2}$.
(ii) By Theorem 5.5(ii), if $U_2$ is a closed convex cone in 0, $U_1 \subset U_2$ is equivalent to $U_2^* \subset U_1^*$.
(iii) When $f$ is Fréchet differentiable at $x$, $df(x; v) = \nabla f(x) \cdot v$, $C_f(x) = \{ h \in \mathbb{R}^n : \nabla f(x) \cdot h \ge 0 \}$ is a closed convex cone in 0, and, by Theorem 5.6, $C_f(x)^* = \{ \lambda \nabla f(x) : \lambda \ge 0 \}$. If there exists $r > 0$ such that $B_r(x_0) \subset U$, then $\mathbb{R}^n = T_{B_r(x_0)}(x) \subset T_U(x_0)$ and $T_U(x_0)^* = \{0\}$. Thence, $\nabla f(x_0) = 0$.

It is readily seen that it is the $f$ and not $U$ that determines if there is equivalence of the primal and dual necessary optimality conditions. So, it would be interesting to characterize the functions $f$ for which $C_f(x)$ is a closed convex cone in 0.

Recalling from Theorem 4.2 that $C_U(x)$ is a closed convex cone in 0 and that $C_U(x) \subset T_U(x)$, we have, from Theorem 6.1 or 6.2(i), $C_U(x) \subset T_U(x) \subset C_f(x)$. This yields the weaker necessary optimality condition

$C_U(x) \subset C_f(x) \Rightarrow C_f(x)^* \subset C_U(x)^*.$ (6.15)

# # 7 Affine Equality and Inequality Constraints

# ## 7.1 Characterization of $T_U(x)$

As a first step in the characterization of the dual of $T_U(x)$, it is useful to consider the case where $U$ is defined by a finite number of affine constraints of the equality or inequality type.

Let $n \ge 1, m \ge 1$, and $k \ge 1$ be integers, $a_1, a_2, \dots, a_m, b_1, b_2, \dots, b_k$ vectors of $\mathbb{R}^n$, and $\alpha_1, \alpha_2, \dots, \alpha_m, \beta_1, \beta_2, \dots, \beta_k$ real numbers. Consider the closed convex set

$U \stackrel{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le \alpha_i, 1 \le i \le m \\ b_j \cdot x = \beta_j, 1 \le j \le k \end{array} \right\}$ (7.1)

and the set of indices of active inequality constraints

$I(x) \stackrel{\text{def}}{=} \{ i : 1 \le i \le m \text{ and } a_i \cdot x = \alpha_i \}.$ (7.2)

The other indices correspond to inactive constraints. We say that $U$ is a polyhedral convex set since it is the intersection of a finite collection of closed half-spaces by expressing each equality constraint as two inequalities.