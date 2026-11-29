
parameters $p_1, \ldots, p_k$, we write $\kappa = \kappa(p_1, \ldots, p_k)$. With a few exceptions, we use no universal constants. Symbols denoting constants are tied to the context: distinct constants appearing in different contexts are often denoted by the same symbol.

## 1.2. Topology

All topologies considered in this book are assumed to be Hausdorff. If $\mathcal{T}$ and $\mathcal{S}$ are topologies in a set $X$ and $\mathcal{T} \subset \mathcal{S}$, we say that $\mathcal{S}$ is larger than $\mathcal{T}$, or equivalently that $\mathcal{T}$ is smaller than $\mathcal{S}$. In a topological space $(X, \mathcal{T})$, the closure of $E \subset X$ is denoted by $\operatorname{cl}_{\mathcal{T}} E$. Unless specified otherwise, each $Y \subset X$ is given the subspace topology.

Let $X$ be a topological space. A set $E \subset X$ is a $G_\delta$ set if it is the intersection of countably many open subsets of $X$. Borel sets in $X$ are elements of the smallest $\sigma$-algebra in $X$ containing all open subsets of $X$. A map $\phi$ from $X$ to a topological space $Y$ is called Borel measurable, or merely Borel, if
$$ \phi^{-1}(B) := \{x \in X : \phi(x) \in B\} $$
is a Borel subset of $X$ for every Borel set $B \subset Y$.

A subset $E$ of a topological space $X$ is called sequentially closed if each sequence $\{x_k\}$ in $E$ that converges in $X$ converges to $x \in E$. Each closed subset of $X$ is sequentially closed but not vice versa; see Example 1.2.1 below. If the converse is true, i.e., if every sequentially closed set $E \subset X$ is closed, the space $X$ is called sequential. All closed and all open subsets of a sequential space are sequential. A map $\phi$ from a sequential space $X$ to any topological space $Y$ is continuous whenever
$$ \lim \phi(x_k) = \phi(\lim x_k) $$
for every convergent sequence $\{x_k\}$ in $X$. Each first countable space is sequential, but the converse is false; see Example 10.3.4.

**Example 1.2.1.** Let $\omega_1$ be the first uncountable ordinal, and let $X$ be the space of all ordinals smaller than or equal to $\omega_1$ equipped with the order topology. The set $E = X - \{\omega_1\}$ is sequentially closed but not closed.

Unless specified otherwise, a linear space is a linear space over $\mathbb{R}$. Let $X$ be a linear space. The zero element of $X$ is denoted by $0$, and
$$ A + B := \{x + y : x \in A \text{ and } y \in B\} \quad \text{and} \quad tA := \{tx : x \in A\} $$
for $A, B \subset X$ and $t \in \mathbb{R}$. As usual
$$ -A := (-1)A \quad \text{and} \quad x + A := \{x\} + A $$
for $x \in X$. A set $C \subset X$ is called

- *absorbing* if $X = \bigcup\{tC : t \in \mathbb{R}\}$,
- *symmetric* if $-C = C$,
- *convex* if $tC + (1-t)C \subset C$ for each $0 \le t \le 1$.

The linear hull, or convex hull, of a set $E \subset X$ is, respectively, the intersection of all linear subspaces of $X$ containing $E$, or the intersection of all convex subsets of $X$ containing $E$.

A topology in $X$ for which the maps
$$ (x,y) \mapsto x+y : X \times X \to X \quad \text{and} \quad (t,x) \mapsto tx : \mathbb{R} \times X \to X $$
are continuous is called *linear*. Since each linear topology is induced by a uniformity [28, Example 8.1.17], all topological linear spaces are completely regular [28, Theorem 8.1.21]. A *locally convex* topology is a linear topology that has a neighborhood base at zero consisting of convex sets. A linear space equipped with a linear, or locally convex, topology is called a *topological linear space*, or a *locally convex space*, respectively. In this book we encounter only locally convex spaces.

A seminorm in $X$ is a functional $p : X \to \mathbb{R}$ such that
$$ p(x+y) \le p(x)+p(y) \quad \text{and} \quad p(tx)=|t|p(x) $$
for all $x,y \in X$ and each $t \in \mathbb{R}$. Observe that $p(0)=0 \le p(x)$ for each $x \in X$. A *norm* in $X$ is a seminorm $p$ such that $p(x)=0$ implies $x=0$. A family $\mathcal{P}$ of seminorms is called *separating* if $p(x)=0$ for all $p \in \mathcal{P}$ implies $x=0$. A separating family $\mathcal{P}$ defines a locally convex topology in $X$; the neighborhood base at zero is given by convex symmetric sets
$$ U_{p_1,\ldots,p_k;\varepsilon} := \left\{x \in X : \max\{p_1(x),\ldots,p_k(x)\} < \varepsilon\right\} $$
where $p_1,\ldots,p_k$ are in $\mathcal{P}$ and $\varepsilon>0$. Conversely, each locally convex topology in $X$ is induced by a separating family $\mathcal{P}$ of seminorms [64, Remark 1.38, (b)]. The separating property of $\mathcal{P}$ guarantees that the topology defined by $\mathcal{P}$ is Hausdorff. A locally convex topology induced by a countable separating family $\{p_k : k \in \mathbb{N}\}$ of seminorms is metrizable; for instance, by the metric
$$ \rho(x,y) := \sum_{k=1}^{\infty} 2^{-k} \frac{p_k(x-y)}{1+p_k(x-y)}. $$

A *Fréchet space* is a completely metrizable locally convex space.

Even if a topology in $X$ is defined by an uncountable family of seminorms, there may exist another family of seminorms in $X$ that is countable and defines the same topology. The next example illustrates the situation.

**Example 1.2.2.** Let $\Omega \subset \mathbb{R}^m$ be an open set. The topology $\mathcal{T}$ of locally uniform convergence in $C(\Omega;\mathbb{R}^r)$ is defined by the seminorms
$$ p_K(\phi) := \sup_{x\in K}|\phi(x)| $$
where $K \subset \Omega$ is a compact set and $\phi \in C(\Omega;\mathbb{R}^*)$. Each $x \in \Omega \cap \mathbb{Q}^m$ has an open neighborhood $U_x \Subset \Omega$. Organize $\{U_x : x \in \Omega \cap \mathbb{Q}^m\}$ into a sequence $U_1,U_2,\ldots$, and let $V_j = \bigcup_{i=1}^j U_i$. Since $V_j \subset \Omega$, and since each compact set $K \subset \Omega$ is contained in some $V_j$, it is clear that $\mathcal{T}$ is defined by the seminorms
$$ q_j(\phi) := \sup_{x \in V_j} |\phi(x)|, \quad j=1,2,\ldots. $$
It follows that $\mathcal{T}$ is the metrizable topology of uniform convergence on the sets $V_j$. Thus $\mathcal{T}$ is complete, and $(C(\Omega;\mathbb{R}^m),\mathcal{T})$ is a Fréchet space.

Let $(X,\mathcal{T})$ be a locally convex space. A set $E \subset X$ is called *bounded* if for each convex neighborhood $U$ of zero there is $t>0$ such that $E \subset tU$. Every compact set $E \subset X$ is bounded. In general, $E \subset X$ is bounded if and only if $\lim t_k x_k = 0$ whenever $\{x_k\}$ is a sequence in $E$ and $\{t_k\}$ is a sequence in $\mathbb{R}$ converging to zero [64, Theorem 1.30]. If the topology $\mathcal{T}$ is induced by a family $\mathcal{P}$ of seminorms, then $E \subset X$ is bounded if and only if for each $p \in \mathcal{P}$,
$$ \sup\{p(x) : x \in E\} < \infty. $$

The dual space of $X$, abbreviated as the dual of $X$, is the linear space $X^*$ of all continuous linear functionals $x^* : X \to \mathbb{R}$.$^1$ To begin with, $X^*$ is just a linear space with no topology. However, two locally convex topologies in $X^*$ are easy to introduce:

- the *weak topology* $\mathcal{W}^*$ defined by seminorms
  $$ x^* \mapsto |\langle x^*,x\rangle| : X^* \to \mathbb{R} $$
  where $x \in X$;
- the *strong topology* $\mathcal{S}^*$ defined by seminorms
  $$ \|x^*\|_B := \sup\{|\langle x^*,x\rangle| : x \in B\} $$
  where $x^* \in X^*$ and $B \subset X$ is a bounded set.

Since each singleton $\{x\} \subset X$ is a bounded set, the weak* topology is smaller than the strong topology.

$^1$A notable exception to the notation $X^*$ is the space $\mathcal{D}'$ of distributions defined in Section 3.1 below.

## 1.3. Measures

A *measure*$^2$ in an arbitrary set $X$ is a function $\mu$ defined on all subsets of $X$ that satisfies the following conditions:

- (i) $\mu(\emptyset) = 0$;
- (ii) $\mu(B) \le \mu(A)$ whenever $B \subset A \subset X$;
- (iii) $\mu(\bigcup_{k=1}^{\infty} A_k) \le \sum_{k=1}^{\infty} \mu(A_k)$ whenever $A_k \subset X$ for $k=1,2,\ldots$

$^2$Our concept of measure is often called “outer measure”, and the term “measure” is reserved for the restriction of “outer measure” to the family of all measurable sets. For our purposes, such distinction is superfluous.

Throughout this section, $\mu$ is a measure in a set $X \subset \mathbb{R}^n$. The reduction of $\mu$ to a set $Y \subset X$ is a measure $\mu \lfloor Y$ in $X$ defined by
$$ (\mu \lfloor Y)(A) : = \mu(A \cap Y) $$
for each $A \subset X$. If $\mu = \mu \lfloor Y$, we say that $\mu$ *lives* in $Y$. A set $E \subset X$ is called $\mu$ *measurable* whenever
$$ \mu = \mu \lfloor E + \mu \lfloor (X-E). $$

The *support* of $\mu$ is the set
$$ \text{spt}\ \mu := X - \bigcup \{U \subset X : U \text{ is open in } X \text{ and } \mu(U) = 0\}. $$
Since each subset of $\mathbb{R}^m$ has the Lindelöf property [28, Section 3.8 and Corollary 4.1.6], we have $\mu(X- \text{spt}\ \mu) = 0$. In accordance with the standard terminology, the measure $\mu$ is called

- $\sigma$-finite if $X = \bigcup_{k=1}^{\infty} E_k$ and $\mu(E_k) < \infty$ for $k=1,2,\ldots$,
- Borel if each relatively Borel subset of $X$ is $\mu$ measurable,
- Borel regular if $\mu$ is a Borel measure and each $E \subset X$ is contained in a relatively Borel subset $B$ of $X$ such that $\mu(B) = \mu(E)$,
- Radon if $\mu$ is a Borel regular measure and $\mu(K) < \infty$ for each compact set $K \subset X$,
- metric if $\mu(A \cup B) \ge \mu(A) + \mu(B)$ for each pair $A,B \subset X$ such that $\operatorname{dist}(A,B) > 0$.

A set $E \subset X$ is called $\sigma$-finite if the reduced measure $\mu \lfloor E$ is $\sigma$-finite. The next two theorems are proved in [29, Sections 1.1 and 1.9].

**Theorem 1.3.1.** *Let $\Omega \subset \mathbb{R}^m$ be an open set. Each metric measure in $\Omega$ is a Borel measure. If $\mu$ is a Borel regular measure in $\Omega$, then $\mu \lfloor E$ is a Radon measure for each $\mu$ measurable set $E \subset \Omega$ with $\mu(E) < \infty$. If $\mu$ is a Radon measure in $\Omega$, then the following conditions hold:*

- (1) For each set $A \subset \Omega$,
  $$ \mu(A) = \inf \{\mu(U) : U \subset \Omega \text{ is open and } A \subset U\}, $$
- (2) For each $\mu$ measurable set $A \subset \Omega$,
  $$ \mu(A) = \sup \{\mu(K) : K \subset A \text{ is compact}\}. $$

A set $E \subset X$ with $\mu(E) = 0$ is called $\mu$ *negligible*. Sets $A,B \subset X$ are $\mu$ *equivalent* if $\mu(A \Delta B) = 0$; they are $\mu$ *overlapping* if $\mu(A \cap B) > 0$. Maps $\phi$ and $\psi$ from a set $E \subset X$ to a set $Y$ are $\mu$ *equivalent* if the set
$$ \{\phi \not\equiv \psi\} : = \{x \in E : \phi(x) \not= \psi(x)\} $$
