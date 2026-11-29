# # Chapter 2

# ### Divergence theorem for dyadic figures

Using the idea of W.B. Jurkat, we give an elementary proof of a fairly general divergence theorem for dyadic figures. While this is only a preliminary version of the divergence theorem we intend to establish, it is already a useful tool for studying removable singularities of some classical partial differential equations (Chapter 3 below).

# ## 2.1. Differentiable vector fields

If A is a figure, then for $\mathscr{H}^{n-1}$ almost all $x \in \partial A$ there is a unique *unit exterior normal* of A at x, denoted by $\nu_{A}(x)$. The map

$\nu_{A} : x \mapsto \nu_{A}(x) : \partial A \to \mathbb{R}^{n}$

is defined $\mathscr{H}^{n-1}$ almost everywhere, has only finitely many values, and is $\mathscr{H}^{n-1}$ measurable. Let $E \subset \mathbb{R}^{n}$, and assume that $v : E \to \mathbb{R}^{n}$ belongs to $L^{1}(\partial A, \mathscr{H}^{n-1}; \mathbb{R}^{n})$ for each figure $A \subset E$. A real-valued function

$F : A \mapsto \int_{\partial A} v \cdot \nu_{A} \,d\mathscr{H}^{n-1} \qquad \qquad \qquad (2.1.1)$

defined on all figures $A \subset E$ is called the *flux* of v. In this context it is customary to call v a *vector field*. The term “flux” is derived from a physical example: if v is the vector field of velocities of a fluid moving in the set E, then F(A) is the amount of fluid that flows out of the figure $A \subset E$ in the unit of time.


The next observation says that the flux of a vector field is an *additive function* with respect to nonoverlapping figures. Its simple verification is left to the reader.

> **Observation 2.1.1.** *Let $E \subset \mathbb{R}^{n}$ and assume that $v : E \to \mathbb{R}^{n}$ belongs to* $L^{\infty}(\partial A, \mathscr{H}^{n-1}; \mathbb{R}^{n})$ *for each figure* $A \subset E$. *Then*
> 
> $\int_{\partial (A \cup B)} v \cdot \nu_{A \cup B} \, d\mathscr{H}^{n-1} = \int_{\partial A} v \cdot \nu_{A} \, d\mathscr{H}^{n-1} + \int_{\partial B} v \cdot \nu_{B} \, d\mathscr{H}^{n-1}$
> 
> *for each pair* $A, B \subset E$ *of nonoverlapping figures.*