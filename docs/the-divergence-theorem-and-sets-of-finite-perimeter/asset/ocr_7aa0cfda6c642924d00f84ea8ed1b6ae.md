A function $f \in L_{\mathrm{loc}}^{1}(\Omega)$ is called

+   1. a function of **bounded variation** in $\Omega$, or a **BV function** in $\Omega$, if

$$\|f\|_{L^{1}(\Omega)} + \mathbf{V}(f, \Omega) < \infty,$$

+   2. a function of **locally bounded variation** in $\Omega$, or a **locally BV function** in $\Omega$, if $\mathbf{V}(f, U) < \infty$ for each open set $U \Subset \Omega$.

The family of all BV functions in $\Omega$, or all locally BV functions in $\Omega$, is denoted by $BV(\Omega)$, or $BV_{\mathrm{loc}}(\Omega)$, respectively. Note $BV(\Omega) \subset BV_{\mathrm{loc}}(\Omega)$,

$$\begin{array}{c} \mathbf{B V}(\Omega) = \{ E \subset \Omega : \chi_{E} \in BV(\Omega) \} \} , \\ \mathbf{B V}_{\mathrm{loc}}(\Omega) = \{ E \subset \Omega : \chi_{E} \in BV_{\mathrm{loc}}(\Omega) \} . \end{array}$$

For $f, g \in L^{1}_{\mathrm{loc}}(\Omega)$ and $c \in \mathbb{R}$, a direct verification shows

$$\mathbf{V}(f + g, \Omega) \le \mathbf{V}(f, \Omega) + \mathbf{V}(g, \Omega) \quad \text{and} \quad \mathbf{V}(c f, \Omega) = |c|\mathbf{V}(f, \Omega).$$

It follows that $BV(\Omega)$ and $BV_{\mathrm{loc}}(\Omega)$ are linear spaces, and that the functional $f \mapsto \mathbf{V}(f, \Omega)$ is a seminorm in $BV(\Omega)$. For $f \in L^{1}(\Omega)$, let

$$\|f\|_{BV(\Omega)} : = \|f\|_{L^{1}(\Omega)} + \mathbf{V}(f, \Omega) \tag{5.1.2}$$

and note that $f \mapsto \|f\|_{BV(\Omega)}$ is a norm in $BV(\Omega)$.

# **Proposition 5.1.7.** Let $\{ f_k \}$ be a sequence in $L^{1}_{\mathrm{loc}}(\Omega)$ that converges in $L^{1}_{\mathrm{loc}}(\Omega)$ to a function $f \in L^{1}_{\mathrm{loc}}(\Omega)$. Then

$$\mathbf{V}(f, \Omega) \le \liminf \mathbf{V}(f_k, \Omega).$$

**PROOF.** If $v \in C^{1}_{c}(\Omega; \mathbb{R}^{n})$ and $\|v\|_{L^{\infty}(\Omega; \mathbb{R}^{n})} \le 1$, then

$$\int_{\Omega} f(x) \operatorname{div} v(x) \, d x = \lim _{k} \int_{\Omega} f_{k}(x) \operatorname{div} v(x) \, d x \le \liminf \mathbf{V}\left(f_{k}, \Omega\right),$$

and the proposition follows from the arbitrariness of $v$. $\square$

# ## 5.2. Mollification

A *mollifier* is a nonnegative function $\eta \in C^{\infty}_{c}(\mathbb{R}^{n})$ such that

$$\int_{\mathbb{R}^{n}} \eta(x) \, d x = 1, \quad \operatorname{sp} \eta \subset B(0,1), \quad \text{and} \quad \eta(-x) = \eta(x)$$

for each $x \in \mathbb{R}^{n}$. For $0 < \varepsilon \le 1$, if $\eta$ is a mollifier then so is

$$\eta_{\varepsilon} : x \mapsto \varepsilon^{-n} \eta(\varepsilon^{-1} x) : \mathbb{R}^{n} \to \mathbb{R} .$$