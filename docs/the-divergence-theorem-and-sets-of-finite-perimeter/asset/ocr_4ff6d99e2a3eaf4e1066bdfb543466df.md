# 7.5. *Lipschitz domains*

**PROOF.** For $z \in \mathbb{R}^n$, let $z^\prime = \pi_n(z)$ and $z_n = z \cdot e_n$. Fix $x \in \partial \Omega$. After a suitable rotation about $x$, there are an open cylinder
$$C(x;r,h) = \pi_n[U(x,r)] \times (x_n - h, x_n + h)$$
and a Lipschitz function $g: \mathbb{R}^{n-1} \to \mathbb{R}$ such that
$$\Omega \cap C(x;r,h) = \{y \in C(x;r,h) : g(y^\prime) < y_n\}.$$

Letting $L := \max\{1, \operatorname{Lip} g\}$, and making $r$ smaller, we may assume $h = 2Lr$. If $C_{x,r} := C(x,r, 2Lr)$ and $U_{x,r} := \pi_n[U(x,r)]$, then
$$|g(y^\prime) - x_n| = |g(y^\prime) - g(x^\prime)| \le (\operatorname{Lip} g)|y^\prime - x^\prime| < Lr$$
for each $y^\prime \in U_{x,r}$. It follows that for each $0 \le s < t \le r$, the intersection $\Omega \cap C_{x,r}$ contains the open set
$$C_{x,r}(s,t) := \{y \in C_{x,r} : g(y^\prime) + s < y_n < g(y^\prime) + t\}.$$

We employ the Lipschitz maps
$$\phi: y^\prime \mapsto \left(y^\prime, g(y^\prime)\right) : U_{x,r} \to \partial \Omega \cap C_{x,r},$$
$$\psi: (y^\prime,t) \mapsto \left(y^\prime, g(y^\prime) + t\right) : U_{x,r} \times (0,r) \to \Omega \cap C_{x,r}(0,r),$$
$$\sigma: (y,t) \mapsto \left(y^\prime, y_n + t\right) : (\partial \Omega \cap C_{x,r}) \times (0,r) \to \Omega \cap C_{x,r}(0,r),$$
and for $0 < t \le r$ define a translation
$$\sigma^\tau: y \mapsto \left(y^\prime, y_n + t\right) : \partial \Omega \cap C_{x,r} \to \Omega \cap C_{x,r}(0,r).$$

Note that $\phi$ and $\psi$ are surjective lipeomorphisms whose Jacobians satisfy $1 \le J_\phi \le \beta$ where $\beta := \sqrt{1 + (\operatorname{Lip} g)^2}$, and $J_\psi = J_{\psi^{-1}} = 1$. The diagram

![](bbox=[0.3, 0.8, 0.8, 0.92])

commutes. Given $u: \Omega \to \mathbb{R}$ and $0 < t < r$, let $u^\tau: u \circ \sigma^\tau$; explicitly
$$u^\tau: y \mapsto u[y^\prime, g(y^\prime) + t] : \partial \Omega \cap C_{x,r} \to \mathbb{R}.$$

**PART 1.** $f \in C^1(\Omega) \cap BV(\Omega)$.

*Case 1a.* Let $0 < s < t < r$, and observe that
$$|f^\tau(y) - f^s(y)| = \left|\int_s^t \frac{\partial f}{\partial x_n}[y^\prime, g(y^\prime) + \tau]\, d\tau\right|$$
$$= \left|\int_s^t \frac{\partial f}{\partial x_n}[y^\prime, g(y^\prime) + \tau]\, d\tau\right|$$
$$\le \int_s^t \left|Df[y^\prime, g(y^\prime) + \tau]\right|\, d\tau = \int_s^t |(Df)^*\tau(y)|\, d\tau$$