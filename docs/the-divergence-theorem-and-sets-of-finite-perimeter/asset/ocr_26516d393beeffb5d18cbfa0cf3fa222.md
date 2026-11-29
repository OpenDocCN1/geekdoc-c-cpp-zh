# # Chapter 4

# *Perimeter*

Our goal is to extend the divergence theorem from dyadic figures to more general sets, called the sets of finite perimeter. These sets have two equivalent definitions: geometric, which is intuitive but difficult to work with, and analytic, which is effective but nonintuitive. Both definitions are essential, as they complement each other. In this chapter, we introduce the geometric definition of perimeter, and derive elementary properties of sets whose perimeter is finite. Some of these properties will motivate the analytic concept of variation presented in the next chapter.

# ### 4.1. Measure-theoretic concepts

We wish to define the flux of a vector field $v$ from a set $E \subset \mathbb{R}^n$ so that it resembles the flux of $v$ from a figure, and satisfies the divergence theorem when $v$ and $E$ are sufficiently regular. To this end, we need a “boundary” $B$ and a “unit exterior normal” $\nu$ of a measurable set $E$ such that the equality

```
$$\int_E \operatorname{div} v \, d \mathcal{L}^n = \int_B v \cdot \nu \, d \mathcal{H}^{n-1}$$
```

holds under suitable assumptions. As the left side of this equality depends only on the equivalence class of $E$, so must the right side. Thus ignoring temporarily the issue of “exterior normal”, we will seek a definition of the “boundary” $B$ of $E$ which depends only on the equivalence class of $E$. Such a task cannot be accomplished by topological means only — in particular, we cannot let $B = \partial E$.

Fortunately, there is a suitable measure-theoretic analogue of the topological boundary. For any $E \subset \mathbb{R}^n$, the sets

```
$$\begin{aligned} & \operatorname{ext}_* E := \left\{ x \in \mathbb{R}^n : \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = 0 \right\}, \\ & \operatorname{int}_* E := \operatorname{ext}_*(\mathbb{R}^n - E), \quad \operatorname{cl}_* E := \mathbb{R}^n - \operatorname{ext}_* E \\ & \partial_* E := \partial_* E - \operatorname{int}_* E, \end{aligned}$$
```