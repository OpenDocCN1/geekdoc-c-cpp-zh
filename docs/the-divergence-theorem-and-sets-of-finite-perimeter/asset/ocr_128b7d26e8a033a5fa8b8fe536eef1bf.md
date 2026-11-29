Clearly, each strong solution of the equation $Au = 0$ is also a weak solution. While the converse is generally false, the next theorem, proved in [64, Corollary of Theorem 8.12], asserts that strong and weak solutions are essentially the same when $A$ is an elliptic operator.

# Theorem 3.2.2.

Let $\Omega \subset \mathbb{R}^n$ be an open set, let $A$ be a linear differential operator with constant coefficients, and let $u_w \in L^1(\Omega; \mathbb{C})$ be a weak solution of the equation $Au = 0$. If $A$ is elliptic, there is a strong solution $u_s \in C^\infty(\Omega; \mathbb{C})$ such that $u_s(x) = u_w(x)$ for almost all $x \in \Omega$.

# 3.3. Holomorphic functions

Throughout this section, we assume that $\Omega$ is an open subset of the complex plane $\mathbb{C}$. A complex-valued function $f \in C^1(\Omega; \mathbb{C})$ is called holomorphic if the Cauchy-Riemann equation

$\bar{\partial}f(z) = 0$

is satisfied for all $z \in \Omega$, or equivalently, if the complex derivative $f'(z)$ exists at each $z \in \Omega$.

Making the obvious identification between $\mathbb{C}$ and $\mathbb{R}^2$, we can talk about admissibility of complex-valued functions in the sense of Definition 2.3.1. Explicitly, $f : \Omega \to \mathbb{C}$ is admissible if there are numbers $0 \le s_k < 1$ and disjoint, possibly empty, sets $E_k$ such that $f$ is pointwise Lipschitz in $\Omega - \bigcup_{k=1}^\infty E_k$ and for each $k = 1, 2, \dots$, the following conditions hold:

+   (i) $E_k$ is $\mathcal{H}^{1+s_k}\sigma$-finite, and $H_{s,k}f(z) < \infty$ for each $z \in E_k$;
+   (ii) $\mathcal{H}^{1+s_k}(E_k) > 0$ implies $H_{s,k}f(z) = 0$ for each $z \in E_k$.

The meaning of the symbol $Adm(\Omega; \mathbb{C})$ is clear.

The following theorem generalizes the well-known classical result of A.S. Besicovitch [2].

# Theorem 3.3.1.

Let $f \in Adm(\Omega; \mathbb{C})$ have the complex derivative $f'(z)$ at almost all $z \in \Omega$. Then $f$ can be redefined at the points of discontinuity so that it becomes holomorphic.

# PROOF.

Since $f'(z)$ exists at almost all $z \in \Omega$, the Cauchy-Riemann condition $\bar{\partial}f(z) = 0$ holds for almost all $z \in \Omega$. If $z = x + iy$ and $f = u + iv$, then

$\bar{\partial}f = \frac{\partial u}{\partial x} - \frac{\partial v}{\partial y} + i \left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right) = \div(u, -v) + i \div(v, u)$

where the vector fields $(u, -v)$ and $(v, u)$ belong to $Adm(\Omega; \mathbb{R}^2)$. After a simple calculation, the integration by parts theorem yields

\(\int_\Omega f \bar{\partial}\varphi = - \int_\Omega \varphi \bar{\partial}f = 0\) (*)