# Chapter 7

# Bounded vector fields

We extend the divergence theorem for admissible vector fields from dyadic figures to BV sets. As BV sets need not be compact, we limit our attention to bounded admissible vector fields. While the proof for BV sets is conceptually similar to that for figures, its technical aspects are more involved and require some preparatory results.

# 7.1. Approximating from inside

It follows from Proposition 6.7.3 that each bounded BV set is the $L^1$ limit of a sequence of figures. However, for a bounded BV set $A$, it is generally not possible to find a sequence $\{A_k\}$ of figures which $L^1$ converges to $A$ and satisfies either $A_k \subset A$ for all $k \in \mathbb{N}$ — a convergence from *inside*, or $A \subset A_k$ for all $k \in \mathbb{N}$ — a convergence from *outside*. Indeed, in Example 5.2.6 no sequence of figures $L^1$ converges to “caviar” from outside, to “Swiss cheese” from inside, and to the union of “caviar” and “Swiss cheese” from either side.

On the other hand, I. Tamantini and C. Giacomelli proved that for a bounded BV set $A$ there exists a sequence $\{A_k\}$ of BV sets with additional regularity properties such that $A_k \subset A$ for all $k \in \mathbb{N}$ and $\lim \mathbf{P}(A-A_k) = 0$. In particular, such a sequence $L^1$ converges to $A$ from inside: by Proposition 6.1.1 if $n = 1$, and by the isoperimetric inequality if $n \geq 2$.

Throughout this section, we fix real numbers $0 < \alpha < 1$ and $\beta > 0$, as well as a bounded set $E \in \mathcal{BV}(\mathbb{R}^n)$ such that $\mathrm{cl}_\alpha E = E$. We let

```
$\mathcal{E} := \{ A \in \mathcal{BV}(\mathbb{R}^n) : A \subset E \}$,
```

and for each $A \in \mathcal{E}$, define

```
$F(A) := \beta|E-A| + \mathbf{P}(A) - \alpha \mathcal{H}^{n-1}(\partial_*A \cap \partial_*E).$
```

Note that $F(A)$ depends only on the equivalence class of $A$. The inequality $\alpha \mathcal{H}^{n-1}(\partial_*A \cap \partial_*E) \le \mathbf{P}(A)$ implies that the functional