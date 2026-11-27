Then $\tilde{U}_i \cong \mathbb{C}^*$, on which the coordinates are denoted $(z_0, \dots, z_{i-1}, z_{i+1}, \dots, z_n)$ and the map $\tilde{\phi}_i : \tilde{U}_i \to U_i$ is

$\tilde{\phi}_i(z_0, \dots, z_{i-1}, z_{i+1}, \dots, z_n) = [z_0 : \cdots : z_{i-1} : 1 : z_{i+1} : \cdots : z_n].$

The group $Z_{w_0}$ of $w_i$-th roots of unity acts on $\tilde{U}_i$ by

$\zeta \cdot (z_0, \dots, z_{i-1}, z_{i+1}, \dots, z_n) = (\zeta^{w_0} z_0, \dots, \zeta^{w_{i-1}} z_{i-1}, \zeta^{w_{i+1}} z_{i+1}, \dots, \zeta^{w_n} z_n),$

and it is straightforward to check that this action makes the above into an orbifold chart.

EXERCISE 1.9. Consider the action of $\mathbb{Z}_2$ on the torus $\mathbb{T} = S^1 \times S^1 \subseteq \mathbb{C}^* \times \mathbb{C}^*$, where the nontrivial element of $\mathbb{Z}_2$ acts by

$(e^{it_1}, e^{it_2}) \mapsto (e^{-it_1}, e^{-it_2}).$

Find an explicit atlas of orbifold charts on $X = \mathbb{T}/\mathbb{Z}_2$. What, topologically, is $X$?

EXERCISE 1.10. Consider the action of the symmetric group $S_3$ on $\mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ given by permuting the three coordinates; the resulting topological quotient is the _symmetric product_ $X = S^3(\mathbb{P}^1)$. At which points does the action of $S_3$ have nontrivial isotropy, and what is the isotropy group? Find an explicit atlas of orbifold charts on $X$, and convince yourself that, topologically, $X \cong \mathbb{P}^3$.

# 1.2. Orbifold vector bundles and a first pass at orbifold cohomology.

In general, all of the geometric constructions one might associate to a manifold can be extended appropriately to orbifolds. The philosophy, when defining the orbifold analogue of a manifold construction, is to apply the manifold construction on the charts $\tilde{U}$ and insist that it be equivariant with respect to the actions of the local groups $G$.

This idea is easiest to make precise in the case when the orbifold is a global quotient. For example, in that case, the orbifold analogue of a vector bundle can be defined as follows.

DEFINITION 1.11. Let $\mathcal{X} = [M/G]$ be a global quotient orbifold. Then an _orbifold vector bundle_ on $\mathcal{X}$ consists of a vector bundle $\pi : E \to M$ together with an action of $G$ on $E$ that takes the fiber over each $x \in M$ linearly to the fiber over $gx$. A section of an orbifold vector bundle on $\mathcal{X}$ is a section $s$ of $\pi$ that is equivariant with respect to the $G$-actions on $E$ and $M$.

By carrying out the above construction in orbifold charts, this definition can be extended to arbitrary orbifolds; we refer the reader to [2, Section 2.3] for a careful definition.

Orbifolds also have their own version of the tangent bundle. In the global quotient case, the definition is as follows.

DEFINITION 1.12. Let $\mathcal{X} = [M/G]$ be a global quotient orbifold. Then the _tangent bundle_ to $\mathcal{X}$, denoted $T\mathcal{X}$, is the orbifold vector bundle defined by the ordinary tangent bundle $\pi : TM \to M$, on which $G$ acts by the derivative of its action on $M$.

The typical operations on vector bundles extend to the orbifold setting, so, having defined the tangent bundle $T\mathcal{X}$, one can define the cotangent bundle, its wedge powers $\wedge^k T^*\mathcal{X}$, and sections of $\wedge^k T^*\mathcal{X}$—that is, differential $k$-forms. This leads to a definition of orbifold de Rham cohomology $H_{dR}^*(\mathcal{X})$.