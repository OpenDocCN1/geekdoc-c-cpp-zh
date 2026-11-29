# 6.4. Blow-up

**PROOF.** The first assertion follows from Propositions 4.5.8 and 5.1.3. Select an open set $U \subset \mathbb{R}^n$, $v \in Lip_\rho(U; \mathbb{R}^n)$ with $\|v\|_{L^\infty(U; \mathbb{R}^n)} \leq 1$, and a dyadic figure $B \subset U$ such that $\operatorname{spt} v \subset \operatorname{int} B$. Since $B \cap H_-$ is still a dyadic figure, Theorem 2.3.7 implies

```
\begin{align*}
\int_U \chi_{H_-} \operatorname{div} v(x)\, dx &= \int_{B \cap H_-} \operatorname{div} v(x)\, dx \\
&= \int_{\partial(B \cap H_-)} v \cdot \nu_{B \cap H_-}\, d\mathcal{H}^{n-1} \\
&= \int_{U \cap \partial H_-} v \cdot e_n\, d\mathcal{H}^{n-1} \leq \mathcal{H}^{n-1}(U \cap \partial H_-).
\end{align*}
```

As $v$ is arbitrary, $\mu_{H_-}(U) \leq \mathcal{H}^{n-1}(\partial H_- \cap U)$. For the reverse inequality, choose $\varepsilon > 0$ and find $w \in Lip_\rho(U; \mathbb{R}^n)$ so that $\|w\|_{L^\infty(U; \mathbb{R}^n)} \leq 1$ and

```
$$\mathcal{H}^{n-1}\big(\{x \in \partial H_- \cap U : w(x) \neq e_n\}\big) < \varepsilon;$$
```

cf. Example 5.1.4. If $B \subset U$ is a dyadic figure containing $\operatorname{spt} w$, then calculating as above but backward, we obtain

```
\begin{align*}
\mathcal{H}^{n-1}(U \cap \partial H_-) &\leq \int_{U \cap \partial H_-} w \cdot e_n\, d\mathcal{H}^{n-1} + 2\varepsilon \\
&= \int_U \chi_{H_-} \operatorname{div} w(x)\, dx + 2\varepsilon \leq \mu_{H_-}(U) + 2\varepsilon.
\end{align*}
```

The lemma follows from the arbitrariness of $\varepsilon$ and Theorem 1.3.1.  $\square$

# Theorem 6.4.3. Let $z \in \partial^* E$. Then

```
$$\lim_{r \to 0} \chi_{E_{z,r}} = \chi_{H_-(E,z)}$$
```

in $L^1_{\operatorname{loc}}(\mathbb{R}^n)$, and for each $B(z, s) \Subset \Omega_{z,r}$,

```
$$\lim_{r \to 0} \mu_{E,z,r}\big[B(z, s)\big] = \alpha(n-1)s^{n-1}.$$
```

**PROOF.** In view of the translation and rotation invariance, we may assume that $z = 0$ and $\nu_E(0) = e_n$. We simplify the notation by letting

```
$$U_r = U(0, r), \quad B_r = B(0, r), \quad H_- = H_-(E, 0).$$
```

Recall from (6.3.6) that $H_-$ is the same as that defined in Lemma 6.4.2. Select $R > 0$, and let $\phi_r(x) := r^{-1} x$ for $x \in \mathbb{R}^n$ and $r > 0$. Given $v \in C^1_1(U_R; \mathbb{R}^n)$ with $\|v\|_{L^\infty(U_R; \mathbb{R}^n)} \leq 1$, the equality in (6.4.1) and Lemma 6.3.6, (3) yield

```
\begin{align*}
\int_{U_R} \chi_{E_{0,r}}\, \operatorname{div} v &= \frac{1}{r^{n-1}}\int_{B_{r,R}} \chi_E \operatorname{div}\big(v \circ \phi_r\big) \\
&\leq \frac{\mathbf{V}\big(E \cap B_{r,R}\big)}{r^{n-1}} \leq \beta_3 R^{n-1}
\end{align*}
```