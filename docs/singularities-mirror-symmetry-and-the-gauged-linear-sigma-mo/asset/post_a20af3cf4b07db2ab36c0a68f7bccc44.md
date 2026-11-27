
## Introduction to the gauged linear sigma model

Emily Clader

ABSTRACT. We describe the definition of the gauged linear sigma model (GLSM), focusing specifically on Fan–Jarvis–Ruan–Witten theory and its generalization, the hybrid model. These theories are related, via the celebrated Landau–Ginzburg/Calabi–Yau (LG/CY) correspondence, to the Gromov–Witten theory of complete intersections in weighted projective space. We discuss how the LG/CY correspondence motivates the meaning of the GLSM, and conversely, how a GLSM perspective can be used to prove the correspondence in many cases.

The goal of these lectures is to motivate the definition of the gauged linear sigma model, or GLSM, a generalization of Gromov–Witten theory as well as other (perhaps less familiar) objects such as Fan–Jarvis–Ruan–Witten (FJRW) theory. In particular, we show that, from a GLSM viewpoint, the definition of FJRW theory is an entirely natural analogue of the definition of Gromov–Witten theory. The celebrated Landau–Ginzburg/Calabi–Yau correspondence relates these two theories to one another, and placing both in the more general context of the GLSM hints at a method by which this correspondence could be proven. In the last lecture, we discuss the proof of the Landau–Ginzburg/Calabi–Yau correspondence in genus zero, and we mention ongoing work that points toward a proof in higher genus.

## 1. Preliminaries on orbifolds and Gromov–Witten theory

Before beginning our discussion of the GLSM, we must recall some basics about orbifolds and their cohomology, as well as the definition of Gromov–Witten theory and quantum cohomology.

### 1.1. What is an orbifold?

Roughly speaking, an orbifold is a space locally homeomorphic to the quotient of an open subset of Euclidean space by the action of a finite group. More precisely, paralleling the definition of a manifold, the definition of an orbifold uses the language of an atlas of compatible orbifold charts.

Definition 1.1. Let X be a topological space. An orbifold chart on X consists of

- (1) an open set \( U \subseteq X \);
- (2) an open set \( \tilde{U} \subseteq \mathbb{R}^n \) for some \( n \);
- (3) a smooth action of a finite group $G$ on $\tilde{U}$;
- (4) a continuous, $G$-invariant map $\phi : \tilde{U} \to U$ such that the induced map
  \(\phi : \tilde{U}/G \to U\)
  is a homeomorphism.

From here, one must prescribe what it means for two overlapping orbifold charts to be compatible. This is surprisingly subtle, and we encourage the careful reader to attempt to write down a reasonable definition for herself before reading further.

Definition 1.2. We say that an orbifold chart

\(\tilde{V}/H \xrightarrow{\varphi} V \subseteq X\)

is a subchart of an orbifold chart

\(\tilde{U}/G \xrightarrow{\phi} U \subseteq X\)

if \(V \subseteq U\) and there is a group homomorphism \(\tau : H \to G\) and a smooth embedding
\(\iota : \tilde{V} \hookrightarrow \tilde{U}\) such that

- (1) \(\iota(h \cdot x) = \tau(h) \cdot \iota(x)\) for all \(x \in \tilde{V}\) and \(h \in H\), where \(\cdot\) denotes the group actions of \(H\) on \(\tilde{V}\) and \(G\) on \(\tilde{U}\);
- (2) \(\varphi(x) = \tilde{\phi}(\iota(x))\) for all \(x \in \tilde{V}\);
- (3) for each \(x \in \tilde{V}\), the stabilizer \(H_x\) is isomorphic to the stabilizer \(G_{\iota(x)}\).

Given two orbifold charts

\(\tilde{U}_1/G_1 \xrightarrow{\phi_1} U_1 \subseteq X\) and \(\tilde{U}_2/G_2 \xrightarrow{\phi_2} U_2 \subseteq X\),

we say that these charts are compatible if every point of \(U_1 \cap U_2\) is contained in an open set \(U_3\) for which

\(\tilde{U}_3/G_3 \xrightarrow{\phi_3} U_3 \subseteq X\)

is a subchart of both of the two original charts.

Having defined compatibility of charts, we can finally give a precise definition
of orbifolds.

Definition 1.3. A (smooth) orbifold \(\mathcal{X}\) is a topological space \(X\) together with
a family of compatible charts covering \(X\).

The key point is that, although \(U\) is homeomorphic to \(\tilde{U}/G\), the orbifold chart
remembers more than just the topological quotient \(\tilde{U}/G\): it remembers the action
of \(G\), and specifically, where that action has isotropy. In particular, the definition
of compatibility of orbifold charts implies that each point \(x \in X\) has an isotropy
group that is well-defined up to isomorphism.

Definition 1.4. Let \(\mathcal{X}\) be an orbifold and let \(x \in X\). Choose any orbifold
chart \(\phi : \tilde{U}/G \to U\) with \(x \in U\), and any \(\tilde{x} \in \tilde{U}\) such that \(\phi(\tilde{x}) = x\). Then the
isotropy group (or stabilizer) of \(x\), denoted \(G_x\), is the stabilizer of \(\tilde{x}\) under the action
of \(G\).

Although the definition of \(G_x\) appears to depend on the choice of both the
orbifold chart and the preimage \(\tilde{x}\), choosing a different \(\tilde{x}\) in the same orbifold chart
yields an isomorphic stabilizer because \(\tilde{\phi}\) is \(G\)-invariant, while choosing a different
orbifold chart yields an isomorphic stabilizer by condition (3) of Definition 1.2.

Informally, we often think of orbifolds as though they were manifolds, in which each point with nontrivial stabilizer is labeled with that stabilizer. With this perspective in mind, let us turn to some of the key examples of orbifolds.

EXAMPLE 1.5. Let the cyclic group $\mathbb{Z}_n$ act on $\mathbb{C}$ via multiplication by $n$th roots of unity. As a topological space, the quotient $\mathbb{C}/\mathbb{Z}_n$ is homeomorphic to $\mathbb{C}$, via the map

$$\phi: \mathbb{C}/\mathbb{Z}_n \to \mathbb{C}\\ \phi([z]) = z^n$$

with inverse $z \mapsto [z^{1/n}]$. (Here, we use $[\cdot]$ to denote an equivalence class in the quotient $\mathbb{C}/\mathbb{Z}_n$.) Thus, if one sets $X = \mathbb{C}$, then there is a global orbifold chart on $X$ given by $\widetilde{U} = \mathbb{C}, G = \mathbb{Z}_n$, and

$$\widetilde{\phi}: \widetilde{U} \to X\\ \widetilde{\phi}(z) = z^n.$$

We denote the resulting orbifold by $\mathcal{X} = [\mathbb{C}/\mathbb{Z}_n]$.

In $[\mathbb{C}/\mathbb{Z}_n]$, the isotropy group of any nonzero element $x \in X$ is trivial, whereas the isotropy group of $0 \in X$ is $\mathbb{Z}_n$. As a result, one typically represents the orbifold $[\mathbb{C}/\mathbb{Z}_n]$ graphically as the space $X = \mathbb{C}$ with a copy of the group $\mathbb{Z}_n$ attached to the origin.

EXAMPLE 1.6. Generalizing the above example, let $M$ be any smooth manifold and let $G$ be a finite group acting smoothly on $M$. Then there is an orbifold denoted $[M/G]$ with underlying topological space $X = M/G$. To construct the orbifold charts, one uses the fact that any $x \in M$ for which the $G$-action has isotropy group $G_x$ is contained in a (manifold) chart $U_x \cong \mathbb{R}^k$ for which $U_x$ is invariant under the action of $G_x$. The orbifold charts then consist of the subsets $U_x/G_x \subseteq M/G$ with the quotient maps $\phi_x: \widetilde{U}_x \to U_x/G_x$ and the action of $G_x$ on $\widetilde{U}_x$ induced by the homeomorphism $\widetilde{U}_x \cong U_x$.

Any orbifold of the form $[M/G]$ is referred to as a **global quotient**. A special case, which is surprisingly rich, is the following.

EXAMPLE 1.7. If $M$ is a single point and $G$ is any finite group (acting in the only possible way on a point), we denote the resulting global quotient orbifold by $BG$.

The following example, on the other hand, is provably not a global quotient for some values of the parameters $w_0, \dots, w_n$:

EXAMPLE 1.8. Let $\mathbb{C}^*$ act on $\mathbb{C}^{n+1}$ by

$$\lambda \cdot (z_0, \dots, z_n) = (\lambda^{w_0}z_0, \dots, \lambda^{w_n}z_n),$$

where $w_0, \dots, w_n$ are positive integers. Then there is an orbifold

$$\mathcal{X} = \mathbb{P}(w_0, \dots, w_n),$$

referred to as a **weighted projective space**, in which $X$ is the topological quotient

$$X = (\mathbb{C}^{n+1} \setminus \{0\})/\mathbb{C}^*.$$

To form the orbifold charts, first note that, as in the case of ordinary projective space, each $x \in X$ is contained in one of the subsets

$$U_i = \{[z_0, \dots, z_n] \in (\mathbb{C}^{n+1} \setminus \{0\})/\mathbb{C}^* \mid z_i \neq 0\} \subseteq X.$$
