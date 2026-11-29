# # Chapter 9
## *Mean divergence*

The mean divergence of a vector field is the density of its flux. For controlled vector fields the mean and ordinary divergence coincide almost everywhere. In general, the mean divergence may exist even if the ordinary divergence does not. Viewing the flux of a vector field as an additive function of dyadic figures, we give a sufficient condition under which the mean divergence exists and determines the flux. This is accomplished by replacing the classical variation of an additive function by a suitable Borel measure — the idea originally introduced by B.S. Thomson [73] in the real line. Throughout this chapter, $\Omega$ is a fixed open subset of $\mathbb{R}^n$.

# ## 9.1. The derivative

By $\mathcal{DCE}(\Omega)$ and $\mathcal{DF}(\Omega)$ we denote, respectively, the family of all dyadic cubes and dyadic figures contained in $\Omega$. For $F : \mathcal{DF}(\Omega) \to \mathbb{R}$ and $x \in \Omega$, let

```
$$
\overline{DF}(x) = \sup_{n>0} \inf_{C} \frac{F(C)}{|C|} \quad \text{and} \quad \overline{DF}(x) = \inf_{n>0} \sup_{C} \frac{F(C)}{|C|}
$$
```

where $C \subset \Omega$ is a dyadic cube with $x \in C$ and $d(C) < \eta$. When
$$
\overline{DF}(x) = \overline{DF}(x) \neq \pm \infty,
$$
we call this common value the *derivative* of $F$ at $x$, denoted by $F'(x)$.

**Example 9.1.1.** Let $v \in L_{loc}^{\infty}(\Omega, \mathcal{R}^{n-1}; \mathbb{R}^n)$, and let
$$
F : C \mapsto \int_{\partial C} v \cdot \nu_C d\mathcal{H}^{n-1} : \mathcal{DF}(\Omega) \to \mathbb{R}.
$$
If $v$ is differentiable at $x \in \Omega$, then Corollary 2.1.3 implies
$$
F'(x) = \text{div } v(x).
$$

**Observation 9.1.2.** Let $f \in L_{loc}^1(\Omega)$. If
$$
F : C \mapsto \int_C f(x)dx : \mathcal{DF}(\Omega) \to \mathbb{R},
$$
*then* $F'(x) = f(x)$ *for almost all* $x \in \Omega$.