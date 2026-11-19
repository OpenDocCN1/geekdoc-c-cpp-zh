+   (ii) $\{x_n\}$ in $\mathbb{R}^n$ is a *Cauchy sequence* if \(\forall \varepsilon > 0, \exists N, \forall n, m > N, \quad \|x_n - x_m\|_{\mathbb{R}^n} < \varepsilon\). \(\square\)

A convergent sequence is a Cauchy sequence. All Cauchy sequences in $\mathbb{R}^n$ are convergent to points in $\mathbb{R}^n$. We say that the space $\mathbb{R}^n$ is *complete* for the topology $\mathcal{T}$. The notions of *limit point* and *closed set* can be specified in several ways. We do it via the notions of accumulation point and isolated point.

+   **Definition 4.5.** Let $U$ be a subset of $\mathbb{R}^n$. (i) $a \in U$ is an *isolated point* of $U$ if there exists $r > 0$ such that $B'_r(a) \cap U = \varnothing$. (ii) $a \in \mathbb{R}^n$ is an *accumulation point* of $U$ if $B'_r(a) \cap U \neq \varnothing$ for all $r > 0$. \(\square\)

+   **Definition 4.6.** (i) $a \in \mathbb{R}^n$ is a *limit point* of $U$ if $B_r(a) \cap U \neq \varnothing$ for all $r > 0$. (ii) The *closure* of $U$ is the set of all limit points of $U$. It will be denoted $\overline{U}$. (iii) $F$ is a *closed set* if it contains all its limit points. \(\square\)

+   **Remark 4.2.** (i) Equivalently, $x$ is a *limit point* of $U$, if, for all neighborhoods $V(x)$ of $x$, $V(x) \cap U \neq \varnothing$. (ii) The closure of $U$ is equal to the union of all its isolated and accumulation points. Hence $U \subset \overline{U}$. (iii) The only subsets of $\mathbb{R}^n$ that are both open and closed are $\varnothing$ and $\mathbb{R}^n$. \(\square\)

+   **Definition 4.7.** Let $A$ and $B$ be two subsets of $\mathbb{R}^n$. (i) $A \backslash B \stackrel{\text{def}}{=} \{x \in A : x \notin B\}$. When $A = \mathbb{R}^n$, we write $\complement B$ or $\mathbb{R}^n \backslash B$ and say that $\complement B$ is the *complement* of $B$ in $\mathbb{R}^n$. (ii) The *boundary* of $U \subset \mathbb{R}^n$ is defined as $\overline{U} \cap \overline{\complement U}$. It will be denoted $\partial U$. \(\square\)

It is easy to check that $\partial U = \overline{U} \backslash \text{int} U$, $\overline{U} = \text{int} U \cup \partial U$, and $\overline{\complement U} = \complement \text{int} U \cup \partial U$.

+   **Definition 4.8.** (i) A family $\{G_\alpha\}$ of open subsets of $\mathbb{R}^n$ is an *open cover* of $X \subset \mathbb{R}^n$ if $X \subset \cup_\alpha G_\alpha$. (ii) A nonempty subset $K$ of $\mathbb{R}^n$ is said to be *compact* if each open covering $\{G_\alpha\}$ of $K$ has a finite subcover $\{G_{\alpha_i} : 1 \le i \le k\}$. \(\square\)

**Theorem 4.2** (Heine–Borel). Let $\varnothing \neq U \subset \mathbb{R}^n$. $U$ is compact if and only if $U$ is closed and *bounded*.