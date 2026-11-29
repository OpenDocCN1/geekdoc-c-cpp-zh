The arbitrariness of $\varepsilon$ implies $\mathfrak{H}_{\delta}^{n}(A)=0$. As $\delta$ is also arbitrary, the proposition follows. $\square$

Throughout the remainder of this book, $\rho(n):=\frac{1}{8} n^{-3 / 2}$ is a fixed number. A bounded set $E \in \mathcal{B V}\left(\mathbb{R}^{n}\right)$ is called regular if $|E|>0$ and

$\frac{|E|}{d(E) \mathbf{P}(E)}>\rho(n) .$

A direct calculation shows that each cube $C \subset \mathbb{R}^{n}$ is a regular BV set.

We note that the value of $\rho(n)$ to a large extent arbitrary. Our choice simplifies the proof of Lemma 7.3.2 below, but any positive value of $\rho(n)$ which makes cubes regular can be used; cf. Example 7.3.3 below.

Recall from Section 4.2 that the shape $s(E)$ of a bounded set $E \subset \mathbb{R}^{n}$ of positive diameter is defined as the ratio $|E| / d(E)^{n}$. Suppose that a bounded set $E \in \mathcal{B V}\left(\mathbb{R}^{n}\right)$ is regular. If $n=1$ then $s(E)>\rho(n)$, since $\mathbf{P}(E) \geq 1$. If $n \geq 2$, then the isoperimetric inequality implies $|E|^{n-1} \leq \gamma^{n} \mathbf{P}(E)^{n}$ where $\gamma=\gamma(n)>0$. Thus

$\begin{aligned} s(E) & \geq \gamma^{-n} \frac{|E|^{n-1}}{\mathbf{P}(E)^{n}} \cdot \frac{|E|}{d(E)^{n}}=\gamma^{-n}\left(\frac{|E|}{d(E) \mathbf{P}(E)}\right)^{n}>\left[\frac{\rho(n)}{\gamma}\right]^{n}, \end{aligned}$

and we see that the shapes of regular bounded BV sets are bounded away from zero.

# Lemma 7.3.2. Let $A \in \mathcal{B V}_{\text {loc }}\left(\mathbb{R}^{n}\right)$ and $x \in \operatorname{int}_{A} A$. If a cube $C$ containing $x$ is sufficiently small, then $A \cap C$ is a regular BV set.

**PROOF.** If $r:=d(C)$, then Corollary 4.2.5 implies

$\mathbf{P}\left(A \cap C\right) \leq \mathfrak{H}^{n-1}\left(\partial_{*} A \cap B(x, r)\right)+\mathbf{P}(C) .$

and we calculate:

$\begin{aligned} \frac{r \mathbf{P}\left(A \cap C\right)}{|C|} & \leq \frac{r^{n}}{|C|} \cdot \frac{\mathfrak{H}^{n-1}\left[\partial_{*} A \cap B(x, r)\right]}{r^{n-1}}+\frac{d(C) \mathbf{P}(C)}{|C|} \\ &=n^{3 / 2} \frac{\mathfrak{H}^{n-1}\left[\partial_{*} A \cap B(x, r)\right]}{r^{n-1}}+\frac{1}{4 \rho(n)} . \end{aligned}$

By the definition of int$_{*} E$ and Lemma 4.2.3,

$\begin{array}{ll} \lim _{r \rightarrow 0} & \frac{\mathfrak{H}^{n-1}\left[\partial_{*} A \cap B(x, r)\right]}{r^{n-1}}=0 \quad \text { and } \quad \lim _{r \rightarrow 0} \frac{|A \cap C|}{|C|}=1 . \end{array}$

Hence for each sufficiently small $r$,

$\frac{d(A \cap C) \mathbf{P}\left(A \cap C\right)}{|A \cap C|} \leq \frac{r \mathbf{P}\left(A \cap C\right)}{|C|} \cdot \frac{|C|}{|A \cap C|} \leq \frac{1}{2 \rho(n)} \cdot 2=\frac{1}{\rho(n)}$

and the lemma follows. $\square$

# Example 7.3.3. Assume that $n=2$, and choose an integer $k \geq 8$. For $i=1, \ldots, k$, let $U_{i}$ be the set

$\left\{(x, y) \in \mathbb{R}^{2}: 0<y<x^{2} \tan \frac{2 \pi}{k} \text { and } x>0\right\}$