
$P = \{(C_1, x_1), \dots, (C_p, x_p)\}$ is a $(\delta \upharpoonright N_k)$-fine dyadic partition, then $|P| \subset \Omega_k$.
By Henstock's lemma,

![](img/36b4c32b0578ddea9d7da17b31ad6c87_213_0.png)

and hence $\mathrm{VG}(N_k) \le \mathrm{V}_{\delta \upharpoonright N_k}(N_k) \le \varepsilon$. The arbitrariness of $\varepsilon$ shows that $N_k$ is $\mathrm{VG}$ negligible, and so is $N = \bigcup_{k \in \mathbb{N}} N_k$. It follows that $G \in AC_s(\Omega)$. Since
$G'(x) = F'(x)$ for almost all $x \in \Omega$ by Observation 9.1.2, the first part of the proof implies $G = F$.

The flux of $v \in L_{\mathrm{loc}}^{\infty}(\Omega, \mathscr{H}^{n-1}; \mathbb{R}^n)$ is the additive function
$F: A \mapsto \int_{\partial A} v \cdot \nu_A \, d\mathscr{H}^{n-1}: \mathcal{D}\mathfrak{F}(\Omega) \to \mathbb{R}$.

Let $x \in \Omega$. If the derivative $F'(x)$ exists, we call it the **mean divergence** of $v$ at the point $x$, and denote it by $\mathbf{\check{d}iv}\, v(x)$. The following corollary is a mere reformulation of Theorem 9.2.7.

### Corollary 9.2.8.

*Let the flux $F$ of $v \in L_{\mathrm{loc}}^{\infty}(\Omega, \mathscr{H}^{n-1}; \mathbb{R}^n)$ belong to $AC_s(\Omega)$.*

*Then $F$ is uniquely determined by the mean divergence* $\mathbf{\check{d}iv}\, v$, *which is defined almost everywhere in* $\Omega$. *If* $\mathbf{\check{d}iv}\, v \in L_{\mathrm{loc}}^{1}(\Omega)$, *then for each* $A \in \mathcal{D}\mathfrak{F}(\Omega)$,
$$\int_A \mathbf{\check{d}iv}\, v(x) \, dx = \int_{\partial A} v \cdot \nu_A \, d\mathscr{H}^{n-1}. \tag{9.2.1}$$

### Remark 9.2.9.

If $v \in C(\Omega; \mathbb{R}^n)$, then it follows from Sections 2.4 and 6.7 that under the assumptions of Corollary 9.2.8, equality (9.2.1) holds for each $A \Subset \Omega$ such that $A \in \mathcal{B}\mathrm{V}(\mathbb{R}^n)$. This fact will be made more explicit in the next chapter.

### Remark 9.2.10.

Linear spaces akin to $AC_s(\Omega)$ provide descriptive definitions of various forms of multidimensional conditionally convergent integrals [55, 5, 12, 6, 13, 7, 50]. It is easy to verify that in dimension one, the functions in $AC_s(\mathbb{R})$ coincide with *Denjoy-Perron primitives*, called $AC_g$ *functions* in [65, Chapter 7, Section 8]; cf. [50]. However, the classical definition of $AC_g$-functions depends in an essential way on the order structure of the real line, and its extension to higher dimensions is far from obvious [60]. Thus it is significant that the space $AC_s(\Omega)$ is defined directly in *any* dimension. A typical element of $AC_s(\Omega)$ is the flux of a pointwise Lipschitz vector field $v: \Omega \to \mathbb{R}^n$ whose divergence is not locally integrable; cf. Remark 2.3.8, (2). Although we do not use such vector fields in this book, we believe that they occur naturally and deserve attention. Under less restrictive assumptions, deeper properties of the space $AC_s(\Omega)$ are established in [51].

The following two examples are due to Z. Buczolich.

### Example 9.2.11.

Let $n = 2$ and $\Omega = \mathbb{R}^2$. For $r > 0$ and $x \in \mathbb{R}^n$, let

$$\varphi_r(x) := \begin{cases} \exp\left(-\left|\frac{|x|^2}{|x|^2-r^2}\right|\right) & \text{if } |x| < r, \\ 0 & \text{if } |x| \ge r, \end{cases}$$

and $u_r(x) := (\varphi_r(x), 0)$. Clearly $u_r \in C^\infty(\mathbb{R}^2; \mathbb{R}^2)$, and we have

$$\|u_r\|_{L^\infty(\mathbb{R}^2; \mathbb{R}^2)} = 1 \quad \text{and} \quad \int_{\mathbb{R}^2} |\operatorname{div} u_r| \le 2\pi r.$$

Enumerating a dense countable subset of $\mathbb{R}^2$, define recursively sequences $\{z_k\}$ in $\mathbb{R}^2$ and $\{r_k\}$ in $\mathbb{R}_+$ so that

- (1) $r_1 \le 1/2$ and $r_{k+1} \le r_k/2$ for $k = 1,2,\dots$;
- (2) the family $\{B(z_k, r_k) : k = 1,2,\dots \}$ is disjoint,
- (3) the open set $U = \bigcup_{k=1}^\infty U(z_k, r_k)$ is dense in $\mathbb{R}^2$.

Note that $0 < |U| < 2\pi r_1^2$ and $\mathbf{P}(U) \le 4\pi r_1$.

Claim. If $Z = \{z_k : k = 1,2,\dots \}$ then $\mathbb{R}^2 - U \subset \operatorname{cl} Z$.

Proof. Suppose there are $x \in \mathbb{R}^2 - U$ and $\varepsilon > 0$ such that $U(x,\varepsilon)$ does not meet $Z$. As $\lim r_k = 0$, there exists an integer $p \ge 1$ which satisfies $U(x,\varepsilon/2) \cap B(z_k, r_k) = \emptyset$ for $k > p$. Since $x \notin U$, and since the compact sets $B(z_1, r_1), \dots, B(z_p, r_p)$ are disjoint, we see at once that the open set $U(x,\varepsilon/2) - \bigcup_{k=1}^p B(z_k, r_k)$ is not empty and does not meet $U$. As $U$ is dense in $\mathbb{R}^2$, this is a contradiction.

Let $v_k(x) := u_{r_k}(x - z_k)$ for each $x \in \mathbb{R}^2$, and $v := \sum_{k=1}^\infty v_k$. Clearly $v$ is bounded, Borel measurable, and $C^\infty$ in $U$. By the Claim, $v$ is discontinuous at every $x \in \mathbb{R}^2 - U$. Let $A \in \mathbf{BV}(\mathbb{R}^2)$. For $k = 1,2,\dots$,

$$\int_A \operatorname{div} v_k(x) \, dx = \int_{\partial_* A} v_k \cdot \nu_A \, d\mathcal{H}^1 \qquad (*)$$

by Theorem 6.5.4, and

$$\sum_{k=1}^\infty \int_{\partial_* A} |v_k \cdot \nu_A| \, d\mathcal{H}^1 \le \sum_{k=1}^\infty \mathcal{H}^1[\partial_* A \cap B(z_k, r_k)] \le \mathbf{P}(A)$$

by (2). The function $g = \sum_{k=1}^\infty \operatorname{div} v_k$ belongs to $L^1(\mathbb{R}^2)$, since

$$\sum_{k=1}^\infty \int_{\mathbb{R}^2} |\operatorname{div} v_k| \le 2\pi \sum_{k=1}^\infty r_k \le 2\pi r_1.$$

In view of the previous two inequalities and $(*)$,

$$\int_A g(x) \, dx = \int_{\partial_* A} v \cdot \nu_A \, d\mathcal{H}^1.$$

It follows from Observation 9.1.2 that $g(x) = \operatorname{div} v(x)$ for almost all $x \in \mathbb{R}^2$.

### Example 9.2.12.

According to the notation of Example 9.2.11, we modify $v : \mathbb{R}^2 \to \mathbb{R}^2$ so that it is continuous but not Lipschitz at any $x \in \mathbb{R}^2 - U$.

*Claim.* Let $A \subset \mathbb{R}^2$ be a bounded set. Given $\varepsilon > 0$ and $p \in \mathbb{N}$, there is an integer $q \ge p$ such that $\operatorname{dist}(x, \{z_p, \ldots, z_q\}) < \varepsilon$ for each point $x \in A - U$.

*Proof.* As $A - U$ is bounded, it contains points $x_1, \ldots, x_r$ such that $A - U \subset \bigcup_{i=1}^r U(x_i, \varepsilon/2)$. By the claim of Example 9.2.11, each $U(x_i, \varepsilon/2)$ contains $z_k$, with $k_i \ge p$. Thus $q := \max\{k_1, \ldots, k_r\}$ is the desired integer.

Let $p(1) = 0$, and define recursively a strictly increasing sequence $\{p(i)\}$ of integers so that

$$\operatorname{dist}(x, \{z_{p(i)+1}, \ldots, z_{p(i+1)}\}) < 2^{-i}$$

for every $x \in U(0, i) - U$, $i = 1, 2, \ldots$. Given an integer $k \ge 1$, there is a unique integer $i_k \ge 1$ with $p(i_k) < k \le p(i_k + 1)$, and we let $c_k = 1/i_k$. Observe that $i_k \le i_{k+1}$ for $k = 1, 2, \ldots$ and $\lim_{k \to \infty} i_k = \infty$.

If $w := \sum_{k=1}^{\infty} c_k v_k$, then calculating as in Example 9.2.11, we obtain

$$\operatorname{div} w(x) = \begin{cases} \operatorname{div} w(x) & \text{if } x \in U, \\ 0 & \text{if } x \in \mathbb{R}^2 - U. \end{cases}$$

Clearly $w$ is $C^\infty$ in $U$. Select $x \in \mathbb{R}^2 - U$ and $\varepsilon > 0$. There is an integer $k \ge 1$ with $c_k < \varepsilon$ and $\eta > 0$ such that $U(x, \eta) \cap U(z_j, r_j) = \emptyset$ for $j = 1, \ldots, k - 1$. Each $y \in U(x, \eta)$ is either in $\mathbb{R}^2 - U$, in which case $w(y) = w(x) = 0$, or in $U(z_j, r_j)$ where $j \ge k$, in which case

$$|w(y) - w(x)| = c_j |v_j(y)| \le c_j \le c_k < \varepsilon.$$

Consequently $w$ is continuous at $x$. On the other hand, if $x \in \mathbb{R}^2 - U$ then $x \in U(0, i_k) - U$ for all sufficiently large $k \in \mathbb{N}$. Since $p(i_k) < k \le p(i_k + 1)$, we obtain $|z_k - x| < 2^{-i_k}$. Hence

$$\frac{|w(z_k) - w(x)|}{|z_k - x|} \ge 2^{i_k} c_k |v_k(z_k)| \ge \frac{2^{i_k}}{i_k}$$

for all sufficiently large $k \in \mathbb{N}$. It follows that $w$ is not Lipschitz at $x$.

We note that V. Shapiro [67] studied the mean divergence of vector fields by a completely different method.
