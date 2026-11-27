
The projection $\pi|_Z: E|_Z \to Z$ is flat, and so defines a map

$$
\pi|_Z^*: A_k(Z) \to A_{k+r}(E|_Z)
$$

$$
[V] \mapsto [\pi|_Z^{-1}(V)].
$$

It is a (nontrivial) fact that this map is an isomorphism. We denote its inverse by $0|_Z^*: A_{k+r}(E|_Z) \to A_k(Z)$, as we may view it as pullback by the zero section $0|_Z: Z \to E|_Z$. With this setup, one can define the following:

### DEFINITION 1.3. The refined Euler class of $E \to X$ with respect to $s \in \Gamma(X, E)$ is the pullback of the normal cone of $Z$ in $X$ via the zero section:

$$
e(E, s) := 0|_Z^*([C_Z X]).
$$

The pullback preserves codimension, so this class lies in $A_{n-r}(Z)$.

### DEFINITION 1.4. Define the virtual class

$$
[Z]^{vir} := e(E, s).
$$

It is an exercise to check that this class satisfies the properties desired of a virtual fundamental class, and agrees with the previous definition in the special case where $s$ is transverse to the zero section or $s = 0$.

We will see below that the virtual class for the moduli space of stable maps to projective space is in fact a special case of this construction.

## 2. Stable maps to projective space

In this section we construct a virtual fundamental class on $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ using the refined Euler class.

### 2.1. Spaces of sections.

We begin by defining a virtual fundamental class for a space of sections of a vector bundle over a family of curves. We define the moduli space of sections below and realize it as the zero locus of a section of a vector bundle. In Section 2.2 we will see that $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ itself is a space of sections.

Let $\pi: C \to S$ be a flat (and proper) family of pre-stable curves lying over a smooth variety (or stack) $S$. Let $\mathcal{V} \to \mathcal{C}$ be a vector bundle on $\mathcal{C}$. For each geometric point $s \in S$, the fiber of $\pi$ is a (at worst) nodal curve $C_s$, equipped with a vector bundle $V_s \to C_s$.

![](img/7f7c40051ee673381f85912431adc094_103_0.png)

### DEFINITION 2.1. Let $\pi: \mathcal{C} \to S$ and $\mathcal{V} \to \mathcal{C}$ be defined as in the introduction to this section. Define the *space of sections* of $\mathcal{V}$ to be

$$
\text{tot}(\pi, \mathcal{V}) := \text{Spec}(\text{Sym}(\mathbb{R}^1\pi_*(\omega_\pi \otimes \mathcal{V}^\vee))),
$$

where $\omega_\pi$ is the relative dualizing sheaf for $\pi$.

Given a sheaf $\mathcal{A}$ over $S$, recall that the $s$-points of $\text{Spec}(\text{Sym}(\mathcal{A}))$ are the elements of $\text{hom}(\mathcal{A}, \mathcal{O}_S)$. With this we observe that

(2.1)
$$
\text{tot}(\pi, \mathcal{V})|_s = \text{hom}(\mathbb{R}^1\pi_*(\pi_\omega \otimes \mathcal{V}^\vee)_s, \mathcal{O}_s)
= \text{hom}(\mathbb{R}^1\pi_{s*}(\pi_\omega \otimes \mathcal{V}^\vee)_s, \mathcal{O}_s)
= \Gamma(\mathcal{C}_s, \mathcal{V}_s).
$$

justifying the terminology space of sections. Here the second equality is by base change (see [20], or [27, Theorem 1.2] for a summary of the case at hand). The third equality is Serre duality. In fact a stronger statement is true.

### DEFINITION 2.2. [5, Definition 2.1] Define the contravariant functor

$$
\text{sec}_Y: \text{Schemes} \rightarrow \text{Set}
$$

which sends a scheme $T$ to the set of pairs $(\rho, p)$, where $\rho: T \rightarrow S$ is a morphism and $p \in H^0(\mathcal{C}_T, \rho^*\mathcal{L})$ where $\mathcal{C}_T = T \times_S \mathcal{C}$ and $\rho^*\mathcal{L} = \mathcal{C}_T \times_\mathcal{C} \mathcal{L}$. A morphism between $(\rho, p)$ and $(\rho', p')$ is given by a morphism $\tau: \mathcal{C}_T \rightarrow \mathcal{C}_{T'}$ such that $\rho' \circ \tau = \rho$ and under the induced isomorphism $\rho^*\mathcal{L} \rightarrow \tau^*\rho'^*\mathcal{L}$, $p = \tau^*(p')$.

By a similar argument to (2.1) above, one obtains the following.

### PROPOSITION 2.3. [5, Proposition 2.2] The stack $\text{tot}(\pi, \mathcal{V})$ represents the functor $\text{sec}_Y$.

### REMARK 2.4. The notation $\text{tot}(\pi, \mathcal{V})$ is an abuse of notation as the space of sections is not in general a vector bundle and $\pi_*\mathcal{V}$ is not locally free. We hope this will not cause confusion.

The space $\text{tot}(\pi, \mathcal{V})$ is not usually smooth and in fact is not even of pure dimension. Nevertheless we can exploit the ideas of Section 1 to construct a Chow class on $\text{tot}(\pi, \mathcal{V})$ of relative dimension $\chi(\mathcal{C}_s, \mathcal{V}_s)$ over $S$. We will use this in the next section to define a virtual class for $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$.

First, we embed $\mathcal{V}$ into a $\pi$-acyclic vector bundle $\mathcal{A} \rightarrow \mathcal{C}$.

### LEMMA 2.5. If $\pi: \mathcal{C} \rightarrow S$ is projective, there exists an embedding of $\mathcal{V}$ into a vector bundle $\mathcal{A}$ satisfying $\mathbb{R}^1\pi_*(\mathcal{A}) = 0$.

PROOF. Let $\mathcal{O}(1) \rightarrow \mathcal{C}$ be a $\pi$-relatively ample line bundle. Then for sufficiently large $n$,
$$
\mathbb{R}^1\pi_*(\mathcal{V}^\vee(n)) = 0
$$
and the map
$$
\pi^*(\pi_*(\mathcal{V}^\vee(n))) \rightarrow \mathcal{V}^\vee(n)
$$
is surjective. Twisting by $\mathcal{O}(-n)$, we obtain the surjective map
$$
\pi^*(\pi_*(\mathcal{V}^\vee(n)))(-n) \rightarrow \mathcal{V}^\vee.
$$

Dualizing this map gives an embedding $\mathcal{V}$ into
$$
\mathcal{A} := \pi^*(\pi_*(\mathcal{V}^\vee(n)))^\vee(n).
$$

Given such an embedding $\mathcal{V} \hookrightarrow \mathcal{A}$, let $\mathcal{B}$ denote the cokernel. Define

$$
A := \pi_*(\mathcal{A}), \qquad B := \pi_*(\mathcal{B}).
$$

The short exact sequence

$$
0 \to \mathcal{V} \to \mathcal{A} \to \mathcal{B} \to 0
$$

induces a long exact sequence

(2.2)
$$
\begin{aligned}
0 \longrightarrow \pi_*\mathcal{V} \longrightarrow A \longrightarrow B \\
\longrightarrow \mathbb{R}^1\pi_*\mathcal{V} \longrightarrow \mathbb{R}^1\pi_*\mathcal{A} \longrightarrow \mathbb{R}^1\pi_*\mathcal{B} \longrightarrow 0.
\end{aligned}
$$

Note, however, that $\mathbb{R}^1\pi_*\mathcal{A} = 0$ by construction and so $\mathbb{R}^1\pi_*\mathcal{B} = 0$ as well. Because the Euler characteristic is constant in flat families, the fibers of $A$ and $B$ have constant rank. By Grauert's criterion [21, 12.9], they are vector bundles. We conclude that the two-term complex $[A \to B]$ is a resolution of $\mathbb{R}\pi_*\mathcal{V}$ by vector bundles.

Consider the total space $X := \text{tot}(A)$, and the map $\pi : X \to S$ which forgets the section of $\mathcal{A}$. Define $E := \pi^*(B)$ over $X$. The map $A \to B$ induces a section $s \in \Gamma(X, E)$. By (2.2) the zero section $Z(s) \hookrightarrow X$ is exactly $\text{tot}(\pi_*\mathcal{V})$. We are now in the situation of Section 1. We proceed as before.

### DEFINITION 2.6. Define the virtual fundamental class of the space of sections $\text{tot}(\pi_*\mathcal{V})$ to be

$$
[\text{tot}(\pi_*\mathcal{V})]^{\text{vir}} := e(E, s) \in A_k(\text{tot}(\pi_*\mathcal{V})).
$$

Note in the above that $[\text{tot}(\pi_*\mathcal{V})]^{\text{vir}} \in A_k(\text{tot}(\pi_*\mathcal{V}))$, where

$$
k = \dim(\text{tot}(A)) - \text{rank}(E)
= \dim(S) + \text{rank}(A) - \text{rank}(B)
= \dim(S) + \chi(C_s, \mathcal{V}_s),
$$

for $s$ a geometric point of $S$.

One can check that the virtual class is well-defined in the following sense.

### PROPOSITION 2.7. The class $[\text{tot}(\pi_*\mathcal{V})]^{\text{vir}}$ is independent of the choice of embedding $\mathcal{V} \hookrightarrow \mathcal{A}$.

PROOF. This follows from more general constructions such as in [3]. However in this simple case one can prove it more easily. The sketch of the proof is the following:

- (1) Reduce to the case of two embeddings $\mathcal{V} \hookrightarrow \mathcal{A}$ and $\mathcal{V} \hookrightarrow \mathcal{A}'$, where the second map factors through an embedding $\mathcal{A} \hookrightarrow \mathcal{A}'$. This can be accomplished by embedding $\mathcal{A}$ and $\mathcal{A}'$ in a common larger $\pi$-acyclic vector bundle $\tilde{\mathcal{A}}$.

- (2) By a deformation argument, reduce to the case that $\mathcal{A}' = \mathcal{A} \oplus \mathcal{W}''$ and the embedding $\mathcal{A} \hookrightarrow \mathcal{A}'$ is given by $(\text{id}_\mathcal{A}, 0)$ (see [18, Proposition 18.1] for such an argument).

- (3) In this simple case, one observes from the definition that $e(E', s')$ and $e(E, s)$ coincide. $\square$
