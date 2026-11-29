**Lemma 10.3.1.** Let $X$ be a linear space, and let $\mathbf{u}$ be any topology in $X$ that has a neighborhood base at zero consisting of convex sets. If the maps
$z \mapsto x + z: X \to X \quad \text{and} \quad z \mapsto tz: X \to X$
are continuous for every $x \in X$ and every $t \in \mathbb{R}$, then $(X, \mathbf{u})$ is a locally convex space.

PROOF. According to our assumptions, for every $t \in \mathbb{R} \smallsetminus \{0\}$, the map
$z \mapsto tz: (X, \mathbf{u}) \to (X, \mathbf{u})$
is a surjective homeomorphism. Thus if $U$ is a convex neighborhood of zero, then so is $tU$ for each $t \neq 0$. In particular, $U \cap (-U)$ is a neighborhood of zero, and $\mathbf{u}$ has a neighborhood base at zero consisting of convex symmetric sets. Our assumptions also show that for $u, x \in X$ and $t \in \mathbb{R}$, the maps
$(v, z) \mapsto (u + v, x + z) \quad \text{and} \quad (t, z) \mapsto (t, x + tz)$
are surjective homeomorphisms of the spaces $(X, \mathbf{u}) \times (X, \mathbf{u})$ and $\mathbb{R} \times (X, \mathbf{u})$, respectively. Thus it suffices to show that the addition $(x, y) \mapsto x + y$ is continuous at $(0, 0)$, and the scalar multiplication $(t, x) \mapsto tx$ is continuous at $(t, 0)$ for each $t \in \mathbb{R}$. Choose a convex symmetric neighborhood $U \subset X$ of zero. Since $\frac{1}{2} U + \frac{1}{2} U \subset U$, the continuity of addition at $(0, 0)$ follows. Next choose $t \in \mathbb{R}$. If $|t| < 1/2$, then $sz \in U$ for all $z \in U$ and $|s - t| < 1/2$, since $|s| < 1$. If $|t| \geq 1$, then $sz \in U$ for all $z \in \frac{1}{2|t|} U$ and $|s - t| < |t|$, since $|s| < 2|t|$.
This proves the continuity of scalar multiplication at $(t, 0)$. $\square$

**Definition 10.3.2.** A *localizing sequence* $^{2}$ in a locally convex space $X$ is an increasing sequence $\{C_k\}$ of **compact** convex sets such that $0 \in C_1$, and for each $k \in \mathbb{N}$, $t \in \mathbb{R}$, and $x \in X$ there is $k(t, x) \in \mathbb{N}$ with
$x + tC_k \subset C_{k(t, x)}$.

Note that $X = \bigcup_{k=1}^{\infty} C_k$, since $x \in C_{1(x)}$ for each $x \in X$, and that $(X, \mathbf{u})$ is a regular space [64, Theorem 1.11]. According to Proposition 10.2.1, each localizing sequence $\mathbf{C}$ in a locally convex space $(X, \mathbf{u})$ defines a localized topology $\mathbf{u}_{\mathbf{C}}$.

**Theorem 10.3.3.** If $\mathbf{C} = \{C_k\}$ is a localizing sequence in a locally convex space $(X, \mathbf{u})$, then

(1) $\mathbf{u}_{\mathbf{C}}$ is locally convex and sequentially complete,
(2) $E \subset X$ is $\mathbf{u}_{\mathbf{C}}$ bounded if and only if $E$ is contained in some $C_k$.

$^{2}$The terms “localized topology” and “localizing sequence” were introduced in [24] by T. De Pauw.