# Fundamental Solutions of the Laplacian in Dimension 1 and 2

We saw in section 2.7 that the fundamental solution of the operator $-\Delta$ in dimension 3 is $\frac{1}{4\pi}|x|$. More generally, we seek to determine the functions $x \mapsto E_N(x)$, such that $-\Delta E_N = \delta(x = 0)$ over $\mathbb{R}^N$. Evidently, since the Dirac measure appears in this definition, we must work with a concept of weak derivatives.

# A5.1. Dimension 1

The function $x \in \mathbb{R} \mapsto |x|$ is the prototype of a function that is non-differentiable at 0, in the usual sense. Nevertheless, we can define its derivative in the weak sense by transposition: for $\varphi \in C_c^\infty(\mathbb{R})$, we calculate

$$ \int_{\mathbb{R}} |x| \varphi'(x) \, dx = \int_0^\infty x \varphi'(x) \, dx - \int_{-\infty}^0 x \varphi'(x) \, dx $$

Over each domain $[0, \infty[$ and $]-\infty, 0]$, we can integrate by parts and thus obtain

$$ \begin{aligned} \int_{\mathbb{R}} |x| \varphi'(x) \, dx &= -\int_0^\infty \varphi(x) \, dx + \int_{-\infty}^0 \varphi(x) \, dx \\ &= -\int_{\mathbb{R}} \text{sgn}(x) \varphi(x) \, dx. \end{aligned} $$

We conclude from this that $\frac{d}{dx}|x| = \text{sgn}(x)$, the derivative being understood here “in the weak sense”:

$$ \left\langle \frac{d}{dx}|x|, \varphi \right\rangle = -\int_{\mathbb{R}} |x| \varphi'(x) \, dx. $$