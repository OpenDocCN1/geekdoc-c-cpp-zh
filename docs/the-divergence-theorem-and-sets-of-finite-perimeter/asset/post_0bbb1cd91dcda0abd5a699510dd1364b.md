
## Part 2
### Sets of finite perimeter

## Chapter 4
### Perimeter

Our goal is to extend the divergence theorem from dyadic figures to more general sets, called the sets of finite perimeter. These sets have two equivalent definitions: geometric, which is intuitive but difficult to work with, and analytic, which is effective but nonintuitive. Both definitions are essential, as they complement each other. In this chapter, we introduce the geometric definition of perimeter, and derive elementary properties of sets whose perimeter is finite. Some of these properties will motivate the analytic concept of variation presented in the next chapter.

#### 4.1. Measure-theoretic concepts

We wish to define the flux of a vector field $v$ from a set $E \subset \mathbb{R}^n$ so that it resembles the flux of $v$ from a figure, and satisfies the divergence theorem when $v$ and $E$ are sufficiently regular. To this end, we need a “boundary” $B$ and a “unit exterior normal” $\nu$ of a measurable set $E$ such that the equality

$$
\int_E \operatorname{div} v \, d \mathcal{L}^n = \int_B v \cdot \nu \, d \mathcal{H}^{n-1}
$$

holds under suitable assumptions. As the left side of this equality depends only on the equivalence class of $E$, so must the right side. Thus ignoring temporarily the issue of “exterior normal”, we will seek a definition of the “boundary” $B$ of $E$ which depends only on the equivalence class of $E$. Such a task cannot be accomplished by topological means only — in particular, we cannot let $B = \partial E$.

Fortunately, there is a suitable measure-theoretic analogue of the topological boundary. For any $E \subset \mathbb{R}^n$, the sets

$$
\begin{aligned}
& \operatorname{ext}_* E := \left\{ x \in \mathbb{R}^n : \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = 0 \right\}, \\
& \operatorname{int}_* E := \operatorname{ext}_*(\mathbb{R}^n - E), \quad \operatorname{cl}_* E := \mathbb{R}^n - \operatorname{ext}_* E \\
& \partial_* E := \operatorname{cl}_* E - \operatorname{int}_* E,
\end{aligned}
$$

depend only on the equivalence class of $E$. We call them, respectively, the *essential exterior, essential interior, essential closure*, and *essential boundary* of $E$. A direct verification shows

$$
\operatorname{int}_* E \subset \operatorname{cl}_* E, \quad \partial_* E = \operatorname{cl}_* E \cap \operatorname{cl}_*(\mathbb{R}^n - E) = \partial_*(\mathbb{R}^n - E),
$$

and from $\operatorname{ext}_*(A \cup B) = \operatorname{ext}_* A \cap \operatorname{ext}_* B$, we obtain

$$
\operatorname{int}_*(A \cap B) = \operatorname{int}_* A \cap \operatorname{int}_* B \quad \text{and} \quad \operatorname{cl}_*(A \cup B) = \operatorname{cl}_* A \cup \operatorname{cl}_* B.
$$

The relationship to the corresponding topological concepts is given by

$$
\operatorname{int} E \subset \operatorname{int}_* E, \quad \operatorname{cl}_* E \subset \operatorname{cl} E, \quad \text{and} \quad \partial_* E \subset \partial E.
$$

Moreover, $\partial_* E = \partial E$ if and only if $\operatorname{cl}_* E = \operatorname{cl} E$ and $\operatorname{int}_* E = \operatorname{int} E$. As the converse is obvious, assume $\partial_* E = \partial E$ and observe that

$$
\operatorname{cl} E = \operatorname{int} E \cup \partial E \subset \operatorname{int}_* E \cup \partial_* E = \operatorname{cl}_* E \subset \operatorname{cl} E
$$

implies $\operatorname{cl}_* E = \operatorname{cl} E$, and hence $\operatorname{int}_* E = \operatorname{int} E$. The obvious inclusion

$$
\operatorname{int}_* E \subset \left\{x \in \mathbb{R}^n: \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = 1\right\}
$$

becomes equality when $E$ is a measurable set.

For $x \in \mathbb{R}^n$, let $x' := \pi_n(x)$ and $x_n := x \cdot e_n$. Given $x \in \mathbb{R}^n$ and positive numbers $r$ and $h$, we define an *open cylinder*

$$
C(x; r, h) := \pi_n(U(x, r)) \times (x_n - h, x_n + h).
$$

**Definition 4.1.1.** An open set $\Omega \subset \mathbb{R}^n$ is called a *Lipschitz domain* if for each point $x \in \partial \Omega$ there are a cylinder $C(x; r, h)$, a function $g \in Lip(\mathbb{R}^{n-1})$, and a rotation $\phi$ of $\mathbb{R}^n$ about $x$ such that

$$
\phi(\Omega) \cap C(x; r, h) = \{y \in C(x; r, h): g(y') < y_n\}.
$$

If $\Omega \subset \mathbb{R}^n$ is a Lipschitz domain, then so is $\mathbb{R}^n - \operatorname{cl} \Omega$. The interiors of figures are Lipschitz domains, and it follows from [66, Theorem 1.5.1] or [29, Section 6.3, Theorem 1] that so are open convex subsets of $\mathbb{R}^n$.

**Proposition 4.1.2.** If $\Omega$ is a *Lipschitz domain*, then $\partial \Omega = \partial_* \Omega$.

**PROOF.** Choose $x \in \partial \Omega$, and let $y_n := y \cdot e_n$ and $y' := \pi_n(y)$ for each $y \in \mathbb{R}^n$. As both $\partial \Omega$ and $\partial_* \Omega$ are invariant with respect to translations and rotations, we may assume that $x = 0$, and that there are a cylinder $C = C(0; r, h)$ and a Lipschitz function $g: \mathbb{R}^{n-1} \to \mathbb{R}$ such that

$$
\Omega \cap C = \{y \in C: g(y') < y_n\}.
$$

Observe $g(0)=0$, and define cones $C_{\pm}:=\{y\in\mathbb{R}^{n}:(\operatorname{Lip} g)|y|\leq\pm y_{n}\}$. Clearly $C_{+}\cap C\subset\Omega\cap C$ and $C_{-}\cap C\cap\Omega=\emptyset$. Since for each $s>0$,

$$
\frac{|C_{\pm}\cap B(0,s)|}{|B(0,s)|}=c
$$

where $0<c\leq1/2$, we see that $x\in\partial\Omega.$

#### 4.2. Essential boundary

We establish some elementary facts about the essential boundaries of arbitrary subsets of $\mathbb{R}^{n}.$

**Observation 4.2.1.** If $A,B\Subset\mathbb{R}^{n}$, then

$$
\partial_{*}(A\cup B)\cup\partial_{*}(A\cap B)\subset\partial_{*}(A-B)\subset\partial_{*}A\cup\partial_{*}B.
$$

**PROOF.** By a direct calculation,

$$
\begin{gathered}
\begin{aligned}
\partial_{*}(A\cup B)&=\operatorname{cl}_{*}(A\cup B)-\operatorname{int}_{*}(A\cup B)\subset\operatorname{cl}_{*}A\cup\operatorname{cl}_{*}B-\operatorname{int}_{*}A\cup\operatorname{int}_{*}B\\
&\subset(\operatorname{cl}_{*}A-\operatorname{int}_{*}A)\cup(\operatorname{cl}_{*}B-\operatorname{int}_{*}B)=\partial_{*}A\cup\partial_{*}B,
\end{aligned} \\
\begin{aligned}
\partial_{*}(A\cap B)&=\operatorname{cl}_{*}(A\cap B)-\operatorname{int}_{*}(A\cap B)\subset\operatorname{cl}_{*}A\cap\operatorname{cl}_{*}B-\operatorname{int}_{*}A\cap\operatorname{int}_{*}B\\
&\subset(\operatorname{cl}_{*}A-\operatorname{int}_{*}A)\cup(\operatorname{cl}_{*}B-\operatorname{int}_{*}B)=\partial_{*}A\cup\partial_{*}B.
\end{aligned}
\end{gathered}
$$

Since $\partial_{*}(A-B)=\partial_{*}[A\cap(\mathbb{R}^{n}-B)]$ and $\partial_{*}(\mathbb{R}^{n}-B)=\partial_{*}B$, the observation follows.

**Proposition 4.2.2.** If $\Omega\subset\mathbb{R}^{n}$ is an open set, then for each $E\Subset\mathbb{R}^{n}$,

$$
\begin{gathered}
\begin{aligned}
\operatorname{int}_{*}E\cap\Omega&=\operatorname{int}_{*}(E\cap\Omega)\cap\Omega,&\operatorname{cl}_{*}E\cap\Omega&=\operatorname{cl}_{*}(E\cap\Omega)\cap\Omega,\\
\partial_{*}E\cap\Omega&=\partial_{*}(E\cap\Omega)\cap\Omega.
\end{aligned}
\end{gathered}
$$

**PROOF.** Since a direct verification shows

$$
\begin{gathered}
\operatorname{int}_{*}E\cap\Omega\subset\operatorname{int}_{*}E\cap\operatorname{int}_{*}\Omega=\operatorname{int}_{*}(E\cap\Omega)\subset\operatorname{int}_{*}E,\\
\operatorname{cl}_{*}E\cap\Omega\subset\operatorname{cl}_{*}(E\cap\Omega)\subset\operatorname{cl}_{*}E,
\end{gathered}
$$

we obtain the first two equalities by intersecting with $\Omega$. The equality for essential boundaries follows.

The *shape* of a bounded set $C\Subset\mathbb{R}^{n}$ is the number

$$
s(C):=\begin{cases}
\frac{|C|}{\alpha(n)|C|^{n}}&\text{if }d(C)>0,\\
0&\text{otherwise.}
\end{cases}
$$

From the isodiametric inequality (1.4.2) we obtain $s(C)\leq\alpha(n)/2^{n}$. The bound is attained when $C$ is a ball.

**Lemma 4.2.3.** Let $\{C_k\}$ be a sequence of subsets of $\mathbb{R}^n$ and $x \in \mathbb{R}^n$. If $\lim d(C_k \cup \{x\}) = 0$ and $\inf s(C_k \cup \{x\}) > 0$, then for each $E \subset \mathbb{R}^n$,

$$
\lim \frac{|E \cap C_k|}{|C_k|} = \begin{cases}
0 & \text{if } x \in \operatorname{ext}_* E,\\
1 & \text{if } x \in \operatorname{int}_* E.
\end{cases}
$$

**PROOF.** Let $d_k = d(C_k \cup \{x\})$ and $B_k = B(x, d_k)$. Observe $C_k \subset B_k$ and $\inf(|C_k|/|B_k|) \ge \inf s(C_k \cup \{x\})/\alpha(n) > 0$. If $x \in \operatorname{ext}_* E$, then

$$
\begin{aligned}
0 &= \lim \frac{|E \cap B_k|}{|B_k|} \ge \limsup \left( \frac{|E \cap C_k|}{|C_k|} \inf \frac{|C_k|}{|B_k|} \right) \\
&\ge \limsup \frac{|E \cap C_k|}{|C_k|} \inf \frac{|C_k|}{|B_k|} \ge 0
\end{aligned}
$$

and hence $\lim(|E \cap C_k|/|C_k|) = 0$. If $x$ belongs to $\operatorname{int}_* E = \operatorname{ext}_* (\mathbb{R}^n - E)$, then by the first part of the proof,

$$
\begin{aligned}
0 &= \lim \frac{|(\mathbb{R}^n - E) \cap C_k|}{|C_k|} \ge \limsup \frac{|C_k| - |E \cap C_k|}{|C_k|} \\
&= 1 - \liminf \frac{|E \cap C_k|}{|C_k|} \ge 0. \qquad \square
\end{aligned}
$$

**Proposition 4.2.4.** If $A, B \subset \mathbb{R}^n$, then $\operatorname{cl}_* A \cap \operatorname{int}_* B \subset \operatorname{cl}_*(A \cap B)$.

**PROOF.** Choose $x \in \operatorname{cl}_* A \cap \operatorname{int}_* B$. There is a sequence $\{r_k\}$ in $\mathbb{R}_+$ such that $\lim r_k = 0$ and

$$
\lim \frac{|A \cap B(x, r_k)|}{|B(x, r_k)|} = a > 0.
$$

Let $B_k := B(x, r_k)$, and observe that

$$
s[(A \cap B_k) \cup \{x\}] \ge \frac{|A \cap B_k|}{(2r_k)^n} = \frac{\alpha(n)}{2^n} \cdot \frac{|A \cap B_k|}{|B_k|} > \frac{\alpha(n)}{2^n} \cdot \frac{a}{2}
$$

for all sufficiently large $k$. Applying Lemma 4.2.3, we obtain

$$
\lim \frac{|(A \cap B) \cap B_k|}{|B_k|} = \lim \frac{|B \cap (A \cap B_k)|}{|A \cap B_k|} \cdot \lim \frac{|A \cap B_k|}{|B_k|} = a.
$$

Consequently $x \in \operatorname{cl}_*(A \cap B). \square$

**Corollary 4.2.5.** If $A$ and $B$ are measurable sets, then

$$
\partial_*(A \cap B) \supset (\partial_* A \cap \operatorname{int}_* B) \cup (\operatorname{int}_* A \cap \partial_* B)
$$

and

$$
\partial_*(A \cap B) \subset (\partial_* A \cap \operatorname{int}_* B) \cup (\operatorname{int}_* A \cap \partial_* B) \cup (\partial_* A \cap \partial_* B).
$$
