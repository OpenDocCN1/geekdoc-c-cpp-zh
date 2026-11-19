In particular,

$$\nabla f(x) = \sum_{i=1}^n \partial_i f(x)e_i,$$

where $\partial_i f(x) = df(x; e_i)$ is the partial derivative of $f$ at $x$ in the direction $e_i$.

Example 3.5 shows that, even if the partial derivatives exist, the gradient may not exist and, a fortiori, semidifferentials $df(x; v)$ may not exist in some directions $v$.

# 3.2.4 Fréchet Differential

In this section, we turn to the notion of differential that is usually found in contemporary books in analysis. For terminological reasons, it will be referred to as the Fréchet differentiability. In finite dimensions, it is equivalent to Hadamard differentiability that is simpler to characterize and can be extended to infinite-dimensional topological vector spaces that do not have a metric structure.

# Definition 3.4.

$f : \mathbb{R}^n \to \mathbb{R}$ is Fréchet differentiable$^{23}$ at $x \in \mathbb{R}^n$ if there exists a linear$^{24}$ map $L(x) : \mathbb{R}^n \to \mathbb{R}$ such that

$$\lim_{v \to 0} \frac{f(x+v) - f(x) - L(x)v}{\|v\|} = 0.$$ (3.14)

# Remark 3.2.

This definition was initially given by M. FRÉCHET [1] in 1911 in the context of functionals, that is, functions of functions. But, in finite dimension, his definition is equivalent to the earlier notion of total differential used by O. Stolz$^{25}$ in 1893, J. Pierpont$^{26}$ in 1905, and W. H. Young$^{27}$ in 1908–1909:

> > “In fact, an equivalent definition had been given in 1908 by M. W. H. YOUNG [1, p. 157], [2, p. 21], who had, besides, explicitly developed the consequences.” (translated from M. FRÉCHET [2])$^{28}$

> > “But, I noticed that this definition was already in Stolz, Grundzüge der Differential und Integral-Rechnung, t. I, p. 133, and in James Pierpont, The theory of functions of real variables, t. I, p. 268. But, it is W. H. Young who was the first to truly show all the advantages in his small Book: The fundamental