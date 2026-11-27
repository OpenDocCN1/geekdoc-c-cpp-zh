+   • $G$ acts freely on $X_\theta^{ss}(G)$

In this case, the GIT quotient is the smooth variety

$X //_\theta G := X_\theta^s(G)/G$

where the right hand side is defined to be the categorical quotient (it is a theorem that this exists as a scheme). As a topological space, $X //_\theta G$ is the usual topological quotient $X_\theta^s(G)/G$. Again, when $\theta$ is understood, we will omit it from the notation. In this note, we will also assume that $X/G$ is a projective variety. In general it is projective over the affine quotient $\text{Spec}(\Gamma(X, \mathcal{O}_X)^G)$.

Whereas the GIT quotient "forgets" the unstable locus $X^{us}$, this information is retained in the stack quotient. The objects of the stack quotient $[X/G]$ over a scheme $S$ are diagrams

```
$\mathscr{P} \longrightarrow X$
$\downarrow$
$S$
```

where $\mathscr{P}$ is a principal $G$-bundle (locally trivial in the étale topology) and $\mathscr{P} \to X$ is a $G$-equivariant map. Morphisms in this category are given by fiber diagrams.

One should picture the GIT quotient $X/G$ as an open subset of the stack quotient $[X/G]$. In a moment we will define quasimaps to $X//_\theta G$ to be certain "stable" maps to the stack quotient $[X/G]$. Motivation for this definition comes from the previous section and the next example.

# Stack EXAMPLE 3.2 (GIT vs stack quotient). Let $\mathbb{C}^*$ act on $\mathbb{C}^{n+1}$ by

(3.1) $\lambda \cdot (x_1, \dots, x_n) = (\lambda x_1, \dots, \lambda x_n)$.

Then if $\theta : \mathbb{C}^* \to \mathbb{C}^*$ is the identity, we have $(\mathbb{C}^{n+1})^{ss} = \mathbb{C}^{n+1} \setminus \{0\}$ and $\mathbb{C}^{n+1}//_\theta \mathbb{C}^* = \mathbb{P}^n$. A map from a scheme $S$ to $\mathbb{P}^n$ is given by a line bundle $\mathcal{L}$ on $S$ and $n+1$ sections of $\mathcal{L}$ that do not simultaneously vanish.

On the other hand, the stack $[\mathbb{C}^{n+1}/\mathbb{C}^*]$ "remembers the origin." By definition, a map from a scheme $S$ to $[\mathbb{C}^{n+1}/\mathbb{C}^*]$ is a principal $\mathbb{C}^*$-bundle on $S$ and an equivariant map $\mathscr{P} \to \mathbb{C}^{n+1}$. As we will see in Example 4.2, this equivariant map is equivalent to a section of $\mathscr{P} \times_{\mathbb{C}^*} \mathbb{C}^{n+1} \to S$ where $\mathcal{L}$ is the line bundle associated to $\mathscr{P}$. Comparing this to the data of a map to $\mathbb{C}^{n+1}//\mathbb{C}^*$, we see that the only difference is that now, the sections of $\mathcal{L}$ are allowed to vanish simultaneously--i.e., we allow the map to "hit the origin."

We close this section with an important example in which a desirable quotient does exist as a scheme, namely certain mixing spaces. Let $\mathscr{P} \to S$ be a principal $G$-bundle with a left $G$-action and let $X$ be an affine $G$-variety. Then $\mathscr{P} \times X$ carries a natural $G$-action defined on closed points by

$g \cdot (p, x) = (gp, gx)$.

We define the mixing space to be the categorical quotient

$\mathscr{P} \times_G X := (\mathscr{P} \times X)/G$.

One can show that the categorical quotient exists as a scheme, and in fact it is a geometric quotient (see for example the discussion in [5, Sec 3]). It has a natural map to $\mathscr{P}/G = S$, with closed fibers isomorphic to $X$. In particular, when $X$ is a vector space and $G$ acts linearly on $X$, the mixing space $\mathscr{P} \times_G V$ is the total space of a vector bundle on $S$.