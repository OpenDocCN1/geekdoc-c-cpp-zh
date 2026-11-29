
Throughout we adhere to the notation of Proposition 10.2.1, and call $\mathbf{u_E}$ the *localization* of the original topology $\mathbf{u}$ by $\mathbf{E}$, or simply the *localized topology* when the original topology $\mathbf{u}$ and localizing family $\mathbf{E}$ are understood from the context.

**Proposition 10.2.2.** *Let $(X, \mathbf{u})$ be a regular space, and let $X$ be the union of an increasing sequence $\mathbf{C} = \{C_k\}$ of closed subsets of $(X, \mathbf{u})$. The localized topology $\mathbf{u_E}$ has the following properties:*

-   (1) A sequence $\{x_i\}$ in $X$ converges in $(\mathbf{X, u_E})$ if and only if $\{x_i\}$ is a sequence in some $C_k$ and $\{x_i\}$ converges in $(X, \mathbf{u})$.
-   (2) If $\mathbf{u}$ is sequential, then so is $\mathbf{u_E}.$

**PROOF.** (1) Let $\{x_i\}$ be a sequence in $X$ converging to $x \in X$ in $(X, \mathbf{u_E})$. As $\mathbf{u} \subset \mathbf{u_E}$, the sequence $\{x_i\}$ converges to $x$ in $(X, \mathbf{u})$. If $\{x_i\}$ is not a sequence in any $C_k$, construct recursively a subsequence $\{y_k\}$ of $\{x_i\}$ so that $y_k \notin C_k$ for $k = 1, 2, \dots$. By regularity, there are $U_k$ in $\mathbf{u}$ such that $C_k \subset \overline{U}_k$ and $y_k \notin \overline{U}_k$. If $x \in C_p$, let $U := \cap_{j=p}^{\infty} U_j$. Since $\{C_k\}$ is increasing,

$$
C_k \cap U = \begin{cases} C_k & \text{if } k \le p, \\ C_k \cap \cap\{U_j : p \le j < k\} & \text{if } k > p \end{cases}
$$

for $k = 1, 2, \dots$. Thus $U$ is a neighborhood of $x$ in $(X, \mathbf{u_E})$ that contains no $y_k$ with $k \ge p$ — a contradiction. Since each $C_k$ is $\mathbf{u}$ closed, the converse follows from Proposition 10.2.1, (i).

(2) By Proposition 10.2.1, (i), each $C_k$ is $\mathbf{u_E}$ closed. Suppose $\mathbf{u}$ is sequential, and $E \subset X$ is sequentially closed in $(X, \mathbf{u_E})$. Let $\{x_i\}$ be a sequence in $E \cap C_k$ converging in $(X, \mathbf{u})$. Property (1) shows that $\{x_i\}$ converges to $x \in C_k$ in $(X, \mathbf{u_E})$. By our assumption, $x \in E \cap C_k$. Thus $E \cap C_k$ is sequentially closed, and hence closed, as $C_k$ is arbitrary, $E$ is closed in $(X, \mathbf{u_E})$ according to Proposition 10.2.1, (2). $\square$

**Remark 10.2.3.** Sequences $\{C_j\}$ and $\{D_k\}$ of sets are called *interlacing* if each $C_j$ is contained in some $D_k$, and each $D_k$ is contained in some $C_j$. Let $(X, \mathbf{u})$ be a topological space, and let $\mathbf{E}$ and $\mathbf{D}$ be interlacing increasing sequences of subsets of $X$. If $X = \bigcup \mathbf{E}$, then $X = \bigcup \mathbf{D}$ and $\mathbf{u_E} = \mathbf{u_D}$ by Proposition 10.2.1, (i); cf. Proposition 3.6.2.

## 10.3. Locally convex spaces

The following lemma is a convenient tool for applying the results of Section 10.2 to locally convex spaces.

**Lemma 10.3.1.** Let $X$ be a linear space, and let $\mathbf{u}$ be any topology in $X$ that has a neighborhood base at zero consisting of convex sets. If the maps
$$z \mapsto x + z: X \to X \quad \text{and} \quad z \mapsto tz: X \to X$$
are continuous for every $x \in X$ and every $t \in \mathbb{R}$, then $(X, \mathbf{u})$ is a locally convex space.

**PROOF.** According to our assumptions, for every $t \in \mathbb{R} \smallsetminus \{0\}$, the map
$$z \mapsto tz: (X, \mathbf{u}) \to (X, \mathbf{u})$$
is a surjective homeomorphism. Thus if $U$ is a convex neighborhood of zero, then so is $tU$ for each $t \neq 0$. In particular, $U \cap (-U)$ is a neighborhood of zero, and $\mathbf{u}$ has a neighborhood base at zero consisting of convex symmetric sets. Our assumptions also show that for $u, x \in X$ and $t \in \mathbb{R}$, the maps
$$(v, z) \mapsto (u + v, x + z) \quad \text{and} \quad (t, z) \mapsto (t, x + tz)$$
are surjective homeomorphisms of the spaces $(X, \mathbf{u}) \times (X, \mathbf{u})$ and $\mathbb{R} \times (X, \mathbf{u})$, respectively. Thus it suffices to show that the addition $(x, y) \mapsto x + y$ is continuous at $(0, 0)$, and the scalar multiplication $(t, x) \mapsto tx$ is continuous at $(t, 0)$ for each $t \in \mathbb{R}$. Choose a convex symmetric neighborhood $U \subset X$ of zero. Since $\frac{1}{2} U + \frac{1}{2} U \subset U$, the continuity of addition at $(0, 0)$ follows. Next choose $t \in \mathbb{R}$. If $|t| < 1/2$, then $sz \in U$ for all $z \in U$ and $|s - t| < 1/2$, since $|s| < 1$. If $|t| \geq 1$, then $sz \in U$ for all $z \in \frac{1}{2|t|} U$ and $|s - t| < |t|$, since $|s| < 2|t|$.
This proves the continuity of scalar multiplication at $(t, 0)$. $\square$

**Definition 10.3.2.** A *localizing sequence* $^{2}$ in a locally convex space $X$ is an increasing sequence $\{C_k\}$ of **compact** convex sets such that $0 \in C_1$, and for each $k \in \mathbb{N}$, $t \in \mathbb{R}$, and $x \in X$ there is $k(t, x) \in \mathbb{N}$ with
$$x + tC_k \subset C_{k(t, x)}.$$

Note that $X = \bigcup_{k=1}^{\infty} C_k$, since $x \in C_{1(x)}$ for each $x \in X$, and that $(X, \mathbf{u})$ is a regular space [64, Theorem 1.11]. According to Proposition 10.2.1, each localizing sequence $\mathbf{C}$ in a locally convex space $(X, \mathbf{u})$ defines a localized topology $\mathbf{u}_{\mathbf{C}}$.

**Theorem 10.3.3.** If $\mathbf{C} = \{C_k\}$ is a localizing sequence in a locally convex space $(X, \mathbf{u})$, then

-   (1) $\mathbf{u}_{\mathbf{C}}$ is locally convex and sequentially complete,
-   (2) $E \subset X$ is $\mathbf{u}_{\mathbf{C}}$ bounded if and only if $E$ is contained in some $C_k$.

$^{2}$The terms “localized topology” and “localizing sequence” were introduced in [24] by T. De Pauw.

**PROOF.** Let $x \in X$ and $t \in \mathbb R$. By Proposition 10.2.1, (ii),
$$
\tau_x : z \mapsto x+z \quad \text{and} \quad \mu_t : z \mapsto tz
$$
are continuous maps of $(X,\mathfrak U)$, since $\tau_x(C_k) \subset C_{k(1,x)}$ and $\mu_t(C_k) \subset C_{k(t,0)}$ for $k=1,2,\ldots$. In view of Lemma 10.3.1, we prove that $\mathfrak U$ is a locally convex topology by showing that it has a neighborhood base at zero consisting of convex sets. To this end, choose $U \in \mathfrak U$ containing zero. Using Proposition 10.2.1, (1), find $U_k \in \mathfrak U$ so that $C_k \cap U = C_k \cap U_k$ for $k=1,2,\ldots$, and observe that each $U_k$ contains zero. There is a convex set $V_0 \in \mathfrak U$ such that $0 \in V_0$ and $\operatorname{cl}_{\mathfrak U} V_0 \subset U_1$. As $C_1 \cap \operatorname{cl}_{\mathfrak U} V_0$ is a compact convex set and
$$
C_1 \cap \operatorname{cl}_{\mathfrak U} V_0 \subset C_1 \cap U_1 = C_1 \cap U \subset C_2 \cap U = C_2 \cap U_2 \subset U_2,
$$
there is a convex set $V_1 \in \mathfrak U$ such that $C_1 \cap \operatorname{cl}_{\mathfrak U} V_0 \subset V_1$ and $\operatorname{cl}_{\mathfrak U} V_1 \subset U_2$; see [64, Theorem 1.10]. Recursively, we define convex sets $V_k \in \mathfrak U$ so that $C_k \cap \operatorname{cl}_{\mathfrak U} V_{k-1} \subset V_k$ and $\operatorname{cl}_{\mathfrak U} V_{k-1} \subset U_k$ for each $k \in \mathbb N$. In particular, we have $C_k \cap V_{k-1} \subset V_k \subset U_{k+1}$ and hence
$$
C_k \cap V_{k-1} \subset C_{k+1} \cap V_k \subset C_{k+1} \cap U_{k+1} = C_{k+1} \cap U \subset U.
$$
As $0 \in C_1 \cap V_0$, the union $V = \bigcup_{k=1}^\infty (C_k \cap V_{k-1})$ is a convex subset of $U$ containing zero. In addition $V \in \mathfrak U$, because $C_j \cap V = C_j \cap \bigcup_{k=j}^\infty V_k$ for $j=1,2,\ldots$.

Let $E \subset X$ be $\mathfrak U$ bounded. Proceeding to a contradiction, assume that $E$ is contained in no $C_k$. It follows from Definition 10.3.2 that there is an increasing sequence $\{j_k\}$ in $\mathbb N$ such that $kC_k \subset C_{j_k}$ for each $k \in \mathbb N$. By our assumption, $E$ contains a sequence $\{x_k\}$ such that $x_k \notin C_{j_k}$, or alternatively $x_k/k \notin C_k$ for all $k \in \mathbb N$. As $E$ is $\mathfrak U$ bounded, the sequence $\{x_k/k\}$ converges to zero in $(X,\mathfrak U)$, contrary to Proposition 10.2.2, (1). Since each $C_k$ is compact, the converse is clear.

As each Cauchy sequence in a topological linear space is bounded, it follows from the previous paragraph that a Cauchy sequence $\{x_j\}$ in $(X,\mathfrak U)$ is a sequence in some $C_k$. By compactness, $\{x_j\}$ has a $\mathfrak U$ convergent subsequence, and being Cauchy, it $\mathfrak U$ converges itself. Thus $\{x_j\}$ converges in $(X,\mathfrak U)$ by Proposition 10.2.2, (1). $\square$

Example 10.3.4. Denote by $\mathbb R^\infty$ the linear space of all sequences $\{x_i\}$ in $\mathbb R$ such that $x_i=0$ for all but finitely many $i$. Given $x=\{x_i\}$ and $y=\{y_i\}$ in $\mathbb R^\infty$, let $x\cdot y = \sum_{i=1}^\infty x_i y_i$ and give $\mathbb R^\infty$ the locally convex topology $\mathfrak U$ induced by the norm $|x| := \sqrt{x\cdot x}$. Via the embedding
$$
(x_1,\ldots,x_k) \mapsto (x_1,\ldots,x_k,0,0,\ldots) : \mathbb R^k \to \mathbb R^\infty,
$$
we identify $\mathbb R^k$ with a subspace of $\mathbb R^\infty$, still denoted by $\mathbb R^k$. It is clear that the sets $C_k := \{x \in \mathbb R^\infty : |x| \le k\}$, $k=1,2,\ldots$, form a localizing sequence $\mathfrak C := \{C_k\}$ in $(\mathbb R^\infty,\mathfrak U)$. According to Proposition 10.2.2, (2), the space $(X,\mathfrak U)$
