# 7.7 Fréchet Differentiable Objective Function

Condition (7.27) is the prototype of the necessary condition of the Lagrange multipliers theorem and the Karush–Kuhn–Tucker theorem that will be given in Chapter 5 for nonlinear constraints. In fact when the objective function $f$ is Fréchet differentiable and the constraint functions are affine, we get the necessary condition.

**Theorem 7.13.** Let $U$ be as specified by (7.21) and $f : \mathbb{R}^n \to \mathbb{R}$. If $x$ is a local minimizer of $f$ in $U$ and $f$ is Fréchet differentiable at $x$, then there exist $\lambda = (\lambda_1, ..., \lambda_m) \in \mathbb{R}^m$ and $\mu = (\mu_1, ..., \mu_k) \in \mathbb{R}^k$ such that

\begin{aligned}
\lambda_i \ge 0, \quad a_i \cdot x - \alpha_i \le 0, \quad \lambda_i(a_i \cdot x - \alpha_i) = 0, \quad 1 \le i \le m, \\
b_j \cdot h = 0, \quad 1 \le j \le k, \\
\nabla f(x) + \sum_{i=1}^m \lambda_i a_i + \sum_{j=1}^k \mu_j b_j = 0.
\end{aligned}

We shall see in Chapter 5 that for nonaffine constraints, the $a_i$'s and $b_j$'s will be replaced by the gradient of the corresponding constraint function.

# 7.8 Farkas' Lemma and Its Extension

For $U$ specified by (7.21) and $q \in \mathbb{R}^n$, we have seen the equivalence of the following three conditions:

T_U(x) \subset \{x \in \mathbb{R}^n : q \cdot x \ge 0\} \Longleftrightarrow \{ \lambda_0 q : \lambda_0 \ge 0 \} \subset T_U(x)^* \Longleftrightarrow q \in T_U(x)^*.

This equivalence is an extension of the lemma of J. Farkas [1]19 that can be obtained by replacing the tangent cone $T_U(x)$ by the following closed convex cone in 0:

V \overset{\text{def}}{=} \left\{ x \in \mathbb{R}^n : \begin{array}{l} a_i \cdot x \le 0, \quad 1 \le i \le m \\ b_j \cdot x = 0, \quad 1 \le j \le k \end{array} \right\},

**Lemma 7.1.** Given $q \in \mathbb{R}^n$ and the set $V$ defined in (7.107), the following three conditions are equivalent:

V \subset \{x \in \mathbb{R}^n : q \cdot x \ge 0\} \Longleftrightarrow \{ \lambda_0 q : \lambda_0 \ge 0 \} \subset V^* \Longleftrightarrow q \in V^*.

**Proof.** From Theorem 5.6(ii), $C^* = \{ \lambda_0 q : \lambda_0 \ge 0 \}$. So, if $C^* \subset V^*$, then, for $\lambda_0 = 1$, $q \in V^*$. Conversely, if $q \in V^*$, then for all $\lambda_0 \ge 0$, $\lambda_0 q \in V^*$ since $V^*$ is a cone in 0. So, we have the last two equivalences. As for the first two equivalences, since $V$ and $C = \{x \in \mathbb{R}^n : q \cdot x \ge 0\}$ are both closed convex cones in 0, we have $V \subset C$ if and only if $C^* \subset V^*$ by Theorem 5.5(ii).

This gives the extension of Farkas's lemma to the case of a finite number of linear equalities and inequalities.