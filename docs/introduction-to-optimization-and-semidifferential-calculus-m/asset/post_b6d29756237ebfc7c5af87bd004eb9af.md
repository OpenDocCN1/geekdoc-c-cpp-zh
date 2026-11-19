
**Theorem 5.6.** Let $U, \emptyset \neq U \subset \mathbb{R}^n$, be closed and let $f : U \to \mathbb{R} \cup \{+\infty\}$ be lsc on $U$. Then $\text{argmin } f(U)$ is closed (possibly empty). If, in addition, $f$ has a bounded lower section in $U$, then $\text{argmin } f(U)$ is compact and nonempty.

**Proof.** Since $U$ is closed and $f$ is lsc, the lower sections $\{F_k\}$ in (5.3) are closed and $\text{argmin } f(U)$ is closed as an intersection of closed sets. If, in addition, $f$ has a bounded lower section (there exists $k_0$ such that $F_{k_0}$ is nonempty and bounded), then the closed set $F_{k_0}$ is compact. Therefore, the set of minimizers $\text{argmin } f(U) = \bigcap_{k>m} F_k \subset F_{k_0}$ is compact as a closed subset of the compact set $F_{k_0}$. \(\square\)

**Example 5.9.** Go back to Examples 5.2 and 5.3 for $U, \emptyset \neq U \subset \mathbb{R}^n$. Given $x \in \mathbb{R}^n$, it was shown that $d_U(x) = d_U^*(x)$ and that \(\exists \bar{x} \in \overline{U} \text{ such that } d_U^*(x) \overset{\text{def}}{=} \inf_{y \in \overline{U}} \|x - y\| = \|x - \bar{x}\|.\) (5.10)

To establish that result we have considered the infimum of the square of the distance \(\inf_{y \in U} f(y), \quad f(y) \overset{\text{def}}{=} \|y - x\|^2\) for the continuous function $f$ which has a bounded lower section in $\overline{U}$. By Theorem 5.6, $\text{argmin } f(\overline{U})$ is nonempty and compact. Points of $\text{argmin } f(\overline{U})$ are projections of $x$ onto $\overline{U}$. Denote by $\Pi_U(x)$ this set. If $x \in \overline{U}$, then $\Pi_U(x) = \{x\}$ is a singleton. \(\square\)

## 6 ▶ Ekeland's Variational Principle

Ekeland's variational principle$^8$ in 1974 (I. EKELAND [1]) is a basic tool to get existence of approximate minimizers in the absence of compactness. Its major impact is in the context of spaces of functions. In this section we provide the finite-dimensional version and some of its ramifications.

**Theorem 6.1.** Let $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset$, be lsc and bounded below. Then, for any $\varepsilon > 0$, there exists $x_\varepsilon$ such that \(\inf_{x \in \mathbb{R}^n} f(x) \le f(x_\varepsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon\) (6.1)

and, for any $\eta > 0$, there exists $y$ such that \(\|y - x_\varepsilon\| < \eta, \quad f(y) \le f(x_\varepsilon) - \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|.\) (6.2)

and \(\forall x \in \mathbb{R}^n, x \neq y, \quad f(y) < f(x) + \frac{\varepsilon}{\eta} \|y - x\|.\) (6.3)

$^8$Ivar Ekeland (1944- ).

This implies that, if \( f(x_\epsilon) > \inf f(\mathbb{R}^n) \), then, in any neighborhood of \( x_\epsilon \), there exists a point \( y \) such that \( f(y) < f(x_\epsilon) \).

Proof. Under the assumption of the theorem, the infimum is finite and, for any \( \varepsilon > 0 \), there exists \( x_\epsilon \in \text{dom } f \) such that

\(\inf_{x \in \mathbb{R}^n} f(x) \le f(x_\epsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon\)

so that \( f(x_\epsilon) \) is also finite. Given \( \eta > 0 \), consider the new lsc function

\( g_{\varepsilon/\eta}(y) \stackrel{\text{def}}{=} f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\|. \)

The lower section

\( S \stackrel{\text{def}}{=} \{z \in \mathbb{R}^n : g_{\varepsilon/\eta}(z) \le f(x_\epsilon) \} \)

is not empty, since \( x_\epsilon \in S \), and bounded since

\( f(z) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon) \)

\(\Rightarrow \inf_{x \in \mathbb{R}^n} f(x) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(z) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon)\)

\(\Rightarrow \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon) - \inf_{x \in \mathbb{R}^n} f(x)\)

and \( f(x_\epsilon) - \inf_{x \in \mathbb{R}^n} f(x) \ge 0 \) is finite. By Theorem 5.3(i), the set of minimizers \(\text{argmin } g_{\varepsilon/\eta}\) is not empty and by Theorem 5.6, it is compact. Since \( f \) is lsc, by Theorem 5.1, there exists \( y \in \text{argmin } g_{\varepsilon/\eta} \) such that

\( f(y) = \inf_{z \in \text{argmin } g_{\varepsilon/\eta}} f(z) \)

\(\forall x \in \mathbb{R}^n, \quad f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x) + \frac{\varepsilon}{\eta} \|x - x_\epsilon\|.\)

For \( x = x_\epsilon \),

\( f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x_\epsilon) \Rightarrow f(y) \le f(x_\epsilon) - \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \)

and, from the definition of \( x_\epsilon \),

\( f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x_\epsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon \le f(y) + \varepsilon \Rightarrow \|y - x_\epsilon\| < \eta. \)

Consider the new function

\( g(z) \stackrel{\text{def}}{=} f(z) + \frac{\varepsilon}{\eta} \|z - y\|. \tag{6.4} \)

9From the proof of J. M. Borwein and A. S. Lewis [1, Thm. 7.1.2, pp. 153–154].

By definition, \(\inf_{z \in \mathbb{R}^p} g(z) \le f(y)\) and

\[
\forall z \in \mathbb{R}^p, \quad f(z) + \frac{\varepsilon}{\eta} \|z - x_\varepsilon\| \le f(z) + \frac{\varepsilon}{\eta} \|z - y\| + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow f(y) + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\| = \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - x_\varepsilon\| \right]
\]

\[
\le \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right] + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow f(y) \le \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right] \le f(y) \quad \Rightarrow \quad f(y) = \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right].
\]

To complete the proof, it remains to show that \(y\) is the unique minimizer of \(g\). By construction, \(y\) is a global minimizer of \(f\) on \(\argmin g_{\varepsilon/\eta}\). So, for all \(y' \in \argmin g_{\varepsilon/\eta}, y' \neq y\),

\[
f(y) \le f(y') < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|
\]

and for \(y' \notin \argmin g_{\varepsilon/\eta}\),

\[
f(y) + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\| < f(y') + \frac{\varepsilon}{\eta} \|y' - x_\varepsilon\| \le f(y') + \frac{\varepsilon}{\eta} \|y' - y\| + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow \forall y' \notin \argmin g_{\varepsilon/\eta}, \quad f(y) < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|.
\]

Combining the two inequalities,

\[
\forall y' \in \mathbb{R}^p, y' \neq y, \quad f(y) < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|
\]

and \(y\) is the unique minimizer of \(g\).

Ekeland's variational principle has many interesting ramifications.

**Theorem 6.6** (W. Takahashi [1] existence theorem). Let \(f : \mathbb{R}^p \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset\), be lsc and bounded below. Assume that there exists \(c > 0\) such that for each \(x\) for which \(f(x) > \inf f(\mathbb{R}^p)\),

\[
\exists z \neq x \text{ such that } f(z) \le f(x) - c \|z - x\|. \tag{6.5}
\]

Then \(f\) has a minimizer in \(\mathbb{R}^p\).

**Proof.** It is sufficient to prove the theorem for the function \(f(x)/c\) that amounts to set \(c = 1\). By contradiction, assume that for all \(x, f(x) > \inf f(\mathbb{R}^p)\). By the hypothesis of the theorem,

\[
\exists z_x \neq x \text{ such that } f(z_x) < f(x) - \|z_x - x\|.
\]

But, by Ekeland's variational principle, there exists \(y\) such that

\[
\forall x \in \mathbb{R}^p, x \neq y, \quad f(y) < f(x) + \|y - x\|
\]

(choose \(\varepsilon = 1/n\) and \(\eta = 1\) in the theorem). Since \(z_y \neq y\),

\[
f(y) < f(z_y) + \|y - z_y\| \text{ and } f(z_y) \le f(y) - \|z_y - y\|.
\]

which yields a contradiction.

The above two theorems are intimately related to each other and also related to the following fixed point theorem.

**Theorem 6.3** (J. Caristi [1]'s fixed point theorem).$^{10}$ Let $F : \mathbb{R}^n \to \mathbb{R}^n$. If there exists an lsc function $f : \mathbb{R}^n \to \mathbb{R}$ that is bounded below such that

\[
\forall x \in \mathbb{R}^n, \quad \|x - F(x)\| \le f(x) - f(F(x)), \tag{6.6}
\]

then $F$ has a fixed point.

**Proof.** By Theorem 6.1 with $\epsilon/\eta = 1$, there exists $y$ such that

\[
\forall x \in \mathbb{R}^n, x \neq y, \quad f(y) < f(x) + \|x - y\|.
\]

If $F(y) \neq y$, then

\[
f(y) < f(F(y)) + \|F(y) - y\| \implies f(y) - f(F(y)) < \|F(y) - y\|.
\]

But, by assumption, $f(y) - f(F(y)) \ge \|y - F(y)\|$, which yields a contradiction. Hence $F(y) = y$ and $y$ is a fixed point of $F$.

**Example 6.1.**
For a contracting mapping $F$,

\[
\exists k, 0 < k < 1, \text{ such that } \forall x, y \in \mathbb{R}^n, \quad \|F(y) - F(x)\| \le k \|y - x\|,
\]

choose the function

\[
f(x) \stackrel{\text{def}}{=} \|x - F(x)\| / (1 - k)
\]

which is continuous and bounded below by 0. Then

\[
\begin{aligned}
\forall x \in \mathbb{R}^n, \quad \|x - F(x)\| &= (1 - k) f(x) = f(x) - k f(x) \\
\forall x \in \mathbb{R}^n, \quad f(F(x)) &= \frac{\|F(x) - F(F(x))\|}{1 - k} \le \frac{k}{1 - k} \|x - F(x)\| = k f(x) \\
\implies \forall x \in \mathbb{R}^n, \quad \|x - F(x)\| &= (1 - k) f(x) = f(x) - k f(x) \le f(x) - f(F(x)).
\end{aligned}
\]

The assumptions of Caristi's theorem are verified. This is the Banach fixed point theorem.

## 7 Convexity, Quasiconvexity, Strict Convexity, and Uniqueness

### 7.1 Convexity and Concavity

Different notions of convexity will be introduced to discuss the convexity of $\arg\min f(U)$ and the uniqueness of minimizers. For the supremum, the dual notion is concavity. As for
