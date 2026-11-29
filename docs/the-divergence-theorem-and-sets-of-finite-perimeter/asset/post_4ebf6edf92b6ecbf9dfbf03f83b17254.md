
there is $0 < \varepsilon < r$ with $\|Df\|_{\bar{\Omega} \cap \text{cl } \mathcal{C}_{x,r}(0, \varepsilon)} < \eta$. Applying Proposition 5.5.4, find $p \in \mathbb{N}$ so that $\|Df_k\|_{\bar{\Omega} \cap \text{cl } \mathcal{C}_{x,r}(0, \varepsilon)} < \eta$ for each integer $k \ge p$. Making the integer $p$ larger, we may assume $\|f_k - f_j\|_{L^1(\Omega)} \le \varepsilon \eta$ whenever $k, j \ge p$. Thus for all integers $k, j \ge p$,

$$\|T_x f_k - T_x f_j\|_{L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})} \le 3 \beta \eta .$$

As $\eta$ is arbitrary, there is $T_x f \in L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})$ such that

$$\lim \|T_x f_k - T_x f\|_{L^1(\partial \Omega \cap \mathcal{C}_{x,r}, \mathcal{H}^{n-1})} = 0. \quad (\dagger\dagger)$$

### Case 2b

Choose $z \in \partial \Omega \cap \mathcal{C}_{x,r}$ so that the following holds:

$$T_x f(z) := \lim T_{x_k} f_k(z), \quad (1)$$

$$\lim_{s \to 0} \frac{|\Omega \cap B_s|}{s^n} = \frac{1}{2} \alpha(n), \quad (2)$$

$$\lim_{s \to 0} \frac{\mathcal{H}^{n-1}(\partial \Omega \cap B_s)}{s^{n-1}} = \alpha(n-1), \quad (3)$$

$$\lim_{s \to 0} \frac{\|Df\|_{(\Omega \cap B_s)}}{s^{n-1}} = 0, \quad (4)$$

$$\lim_{s \to 0} \frac{1}{\mathcal{H}^{n-1}(\bar{B}_s \cap \partial \Omega)} \int_{B_s \cap \partial \Omega} |T_x f(z) - Tf(y)| \, d\mathcal{H}^{n-1}(y) = 0. \quad (5)$$

In view of $ (\dagger\dagger)$, Corollary 6.4.4, and Lemma 7.5.2, equalities $ (1)\text{--}(4)$ hold for $\mathcal{H}^{n-1}$ almost all $z \in \partial \Omega \cap \mathcal{C}_{x,r}$. The same is true for equality $ (5)$. Indeed, apply Corollary 6.2.4 to the Radon measure $\mathcal{H}^{n-1} \lfloor_{\partial \Omega}$ and to the zero extension $\overline{T_x f}$ of $T_x f$, we infer that $\mathcal{H}^{n-1}$ almost all $z \in \partial \Omega \cap \mathcal{C}_{x,r}$ are Lebesgue points of $T_x f$.

Define $\rho, \rho'$, and $\rho''$ so that conditions $(\dagger)$ are satisfied. By Case 1b, $\int_{\Omega \cap B_{\rho'}} |T_x f_k(z) - f_k(y)| \, dy \le \rho \int_{\partial \Omega \cap B_{\rho'}} |T_x f_k(z) - T_x f_k(y)| \, d\mathcal{H}^{n-1}(y)$ $+ \rho \beta \|Df_k\|_{(\Omega \cap B_{\rho'})}$ for $k = 1, 2, \dots$ If $k \to \infty$, condition $ (1)$ and Proposition 5.5.4 yield $\int_{\Omega \cap B_{\rho'}} |T_x f(z) - f(y)| \, dy \le \rho \int_{\partial \Omega \cap B_{\rho'}} |T_x f(z) - T_x f(y)| \, d\mathcal{H}^{n-1}(y)$ $+ \rho \beta \|Df\|_{(\Omega \cap B_{\rho'})}.$

Using this inequality and equalities $ (2)\text{--}(5)$, we calculate

$$\lim_{\rho'' \to 0} \frac{1}{|\Omega \cap B_{\rho''}|} \int_{\Omega \cap B_{\rho''}} |T_x f(z) - f(y)| \, dy = 0$$

for $\mathcal{H}^{n-1}$ almost all $z \in \partial \Omega \cap C_{x,r}$. For all such points $z$,
$$
T_{z}f(z) = \lim_{s \to 0} \frac{1}{|\Omega \cap B_{s}|} \int_{\Omega \cap B_{s}} f(y) \, dy
$$
by Remark 6.2.5. As the right side of the previous equality does not depend on $x$, neither does $T_{x,f}(z)$. Hence we write $Tf$ instead of $T_{x,f}$, and the first part of the theorem is proved.

### Case 2c

Assume that $f \in L^{1}(\Omega)$ and $\partial \Omega$ is compact. Then $Tf$ belongs to $L^{1}(\partial \Omega, \mathcal{H}^{n-1})$. Select $v \in C(\text{cl } \Omega; \mathbb{R}^{n}) \cap \text{Adm}(\text{cl } \Omega; \mathbb{R}^{n})$ such that $\text{div} \, v$ belongs to $L^{\infty}(\Omega)$, and observe that $f \, \text{div} \, v$, $v$, and $(Tf) \, v \cdot v_{\Omega}$ belong to $L^{1}(\Omega)$, $L^{1}(\Omega, Df; \mathbb{R}^{n})$, and $L^{1}(\partial \Omega, \mathcal{H}^{n-1})$, respectively. If some $C_{x,r}$ contains $\text{sp} \, v$, then by Case 1c,

$$ \int_\Omega f k \, \text{div} \, v + \int_\Omega v \cdot Df_k = \int_{\partial\Omega} (Tf_k) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

for $k = 1, 2, \dots$. In view of Theorem 2.3.9, this is still true if $\text{sp} \, v \Subset \Omega$. We infer from Case 2a and Proposition 7.5.1 that

$$ \int_\Omega f \, \text{div} \, v + \int_\Omega v \cdot d(Df) = \int_{\partial\Omega} (Tf) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

whenever $\text{sp} \, v \Subset \Omega$ or $\text{sp} \, v \subset C_{x,r}$ for some $x \in \partial \Omega$. Note that we must use Proposition 7.5.1; as $\text{sp} \, v \subset C_{x,r}$ does not imply $v \in C_{c}(\Omega; \mathbb{R}^{n})$, we cannot use Proposition 5.5.4.

Let $\{\varphi_{j} : j \in \mathbb{N}\} \subset C^{\infty}(\mathbb{R}^{n})$ be a partition of unity subordinated to the family $\{\Omega\} \cup \{C_{x,r_{x}} : x \in \partial \Omega\}$ of open sets; see Proposition 7.4.4. Each $v_{j} = v(\varphi_{j} \upharpoonright \text{cl } \Omega)$ is admissible by Proposition 2.3.5, and either $\text{sp} \, v_{j} \subset C_{x,r_{x}}$ for some $x \in \partial \Omega$, or $\text{sp} \, v_{j} \Subset \Omega$. Thus

$$ \int_\Omega f \, \text{div} \, v_j + \int_\Omega v_j \cdot d(Df) = \int_{\partial\Omega} (Tf) \, v_j \cdot v_\Omega \, d\mathcal{H}^{n-1} $$

for $j = 1, 2, \dots$. Since $v(x) = \sum_{j \in \mathbb{N}} \varphi_{j}(x)$ for each $x \in \text{cl } \Omega$, and since $\text{div} \, v(x) = \sum_{j \in \mathbb{N}} \text{div} \, \varphi_{j}(x)$ for each $x \in \Omega$ at which $v$ is differentiable, equality (7.5.2) follows:

$$
\begin{aligned}
\int_\Omega f \, \text{div} \, v + \int_\Omega v \cdot d(Df) &= \sum_{j\in\mathbb{N}} \left( \int_\Omega f \, \text{div} \, v_j + \int_\Omega v_j \cdot d(Df) \right) \\
&= \sum_{j\in\mathbb{N}} \left( \int_{\partial\Omega} (Tf) \, v_j \cdot v_\Omega \, d\mathcal{H}^{n-1} \right) \\
&= \int_{\partial\Omega} (Tf) \, v \cdot v_\Omega \, d\mathcal{H}^{n-1}. \quad \square
\end{aligned}
$$

The function $Tf$ defined in Theorem 7.5.3 is called the *trace* of $f$. We view $Tf$ as the boundary value of $f$.

## Lemma 7.5.4

Let $\Omega \subset \mathbb{R}^n$ be an open set, $f \in BV(\Omega)$, and $\varphi \in C^1(\Omega)$. If $\varphi$ and $D\varphi$ are bounded, then $f\varphi \in BV(\Omega)$ and
$$\|D(f\varphi)\|(\Omega) \le \|\varphi\|_{L^\infty(\Omega)} \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)}.$$

**PROOF.** By Theorem 5.6.3, there is a sequence $\{f_i\}$ in $C^\infty(\Omega) \cap BV(\Omega)$ such that $\lim \|f_i - f\|_{L^1(\Omega)} = 0$ and $\lim \|Df_i\|(\Omega) = \|Df\|(\Omega)$. It follows that $\lim \|f_i\varphi - f\varphi\|_{L^1(\Omega)} = 0$, and Proposition 5.1.7 implies
$$
\begin{aligned}
V(f\varphi, \Omega) &\le \liminf_i \|D(f_i\varphi)\|(\Omega) \\
&= \liminf_i \int_\Omega |\varphi| Df_i + f_i D\varphi \\
&\le \liminf_i \left[ \|\varphi\|_{L^\infty(\Omega)} \|Df_i\|(\Omega) + \|f_i\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)} \right] \\
&= \|\varphi\|_{L^\infty(\Omega)} \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi\|_{L^\infty(\Omega)} < \infty.
\end{aligned}
$$
In particular, $f\varphi \in BV(\Omega)$. $\square$

## Theorem 7.5.5

Let $\Omega \subset \mathbb{R}^n$ be a Lipschitz domain with compact boundary. There is a constant $\gamma > 0$ such that
$$\|Tf\|_{L^1(\partial\Omega, \mathcal{H}^{n-1})} \le \gamma \|f\|_{BV(\Omega)}$$
for each $f \in BV(\Omega)$.

**PROOF.** Since $|Tf| \le T|f|$, we may assume $f \ge 0$. Choose $x \in \partial\Omega$, and find a cylinder $C_x = C(x; r, h)$ and a Lipschitz function $g: \mathbb{R}^{n-1} \to \mathbb{R}$ such that
$$\Omega \cap C_x = \{y \in C_x : g(y') < y_n\}$$
where $y_n = y \cdot e_n$ and $y' = \pi_n(y)$. Let $\beta := \sqrt{1 + (\text{Lip } g)^2}$, and deduce from Corollary 6.4.4, (1) that $-e_n \cdot \nu_\Omega(y) \ge 1/\beta$ for $\mathcal{H}^{n-1}$ almost all $y \in \partial\Omega \cap C_x$. If $\text{spt } f \subset C_x$, then $\text{spt } Tf \subset \partial\Omega \cap C_x$ by (7.5.1). Thus applying equality (7.5.2) to $f$ and $v = -e_n$, we obtain
$$
\begin{aligned}
\int_{\partial\Omega} Tf \, d\mathcal{H}^{n-1} &\le \beta \int_{\partial\Omega} (Tf)(-e_n) \cdot \nu_\Omega \, d\mathcal{H}^{n-1} \\
&= \beta \int_{\Omega} (-e_n) \cdot dDf \le \beta \|Df\|(\Omega).
\end{aligned}
$$
If $f \in BV(\Omega)$ is arbitrary, let $\{\varphi_k : k \in \mathbb{N}\} \subset C_c^\infty(\mathbb{R}^n)$ be a partition of unity subordinated to the family $\{C_x : x \in \partial\Omega\}$. For $k = 1, 2, \dots$,
$$
\begin{aligned}
\int_{\partial\Omega} T(\varphi_k f) \, d\mathcal{H}^{n-1} &\le \beta \|D(\varphi_k f)\|(\Omega) \\
&\le \|Df\|(\Omega) + \|f\|_{L^1(\Omega)} \|D\varphi_k\|_{L^\infty(\Omega)} \quad (*)
\end{aligned}
$$
by Lemma 7.5.4 and the first part of the proof. Since $\partial\Omega$ is compact, and since the family $\{\text{spt } \varphi_k : k \in \mathbb{N}\}$ is locally finite, there is $p \in \mathbb{N}$ and a neighborhood $U$ of $\partial\Omega$ such that $\text{spt } \varphi_k \cap U = \emptyset$ for all integers $k > p$. By equality (7.5.1),
$$g \mapsto T g : BV(\Omega) \to L^1(\partial\Omega, \mathcal{H}^{n-1})$$
