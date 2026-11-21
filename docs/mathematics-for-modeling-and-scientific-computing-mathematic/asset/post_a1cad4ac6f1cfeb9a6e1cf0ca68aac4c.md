
demonstrate the following maximum principle: if \( 0 \le f(x) \le M \) for almost all \( x \in \Omega \), then \( 0 \le u(x) \le M/\lambda \) for almost all \( x \in \Omega \).

The numerical methods used to approximate the solutions to this kind of problem seek to construct a sequence \( (u_h)_{h>0} \), where the parameter \( h > 0 \) measures the approximation "effort". The somewhat vague notion of "effort" is understood as the computation burden: the smaller \( h \) is, the greater the number of unknowns that must be processed, and the greater the memory and time required to perform the computations. The elements of this sequence \( (u_h)_{h>0} \) are vectors for which the number of components depends on \( h \), and those components allow us to define a function meant to approximate the solution \( x \mapsto u(x) \) of the continuous problem:

- using a certain procedure, which can be computed effectively, we define a vector \( u_h \in \mathbb{R}^{N_h} \), with \( \lim_{h \to 0} N_h = \infty \);
- that vector's components make it possible to define a function \( x \in \Omega \mapsto \tilde{u}_h(x) \);
- we seek to show that, for a certain norm \( || \cdot || \), we have \( \lim_{h \to 0} || u - \tilde{u}_h || = 0 \), where \( u \) is the solution of [2.1].

Here we consider functional spaces of infinite dimension. Our choice of norm is therefore not trivial: convergence can be determined for some norms, but not for others, which implies, for example, greater or lesser regularity properties (convergence in the norm \( L^2 \) or \( L^1 \), for example, is less "demanding" than convergence in the norm \( L^\infty \)). We can vaguely distinguish between three families of numerical methods for these problems, which are based on different ways of seeing and interpreting the equation.

- Finite difference (FD) methods are "cross-country" methods, which are the easiest to understand and implement, at first glance. We introduce a subdivision of the domain \( \Omega \) in the form of cubes: the interval \( h > 0 \) measures how fine-grained this subdivision will be. We denote the nodes of this discretization as \( x_i \), so the numerical unknown \( u_i \) can be seen as an approximation of the value \( u(x_i) \) of the solution at the point \( x_i \). The derivatives are approximated with differential quotients. The scheme takes the general form \( \sum_{j=1}^{N_h} \omega_{i,j} u_j = f_i \), where \( f_i = f(x_i) \). (Note that this assumes there is sufficient regularity on \( f \), for example \( f \) is continuous.) The weights \( \omega_{i,j} \) are constructed in such a way that the consistency error tends to 0 when the grid becomes more fine-grained\(^2\): \( \lim_{h \to 0} (\sum_{j=1}^{N_h} \omega_{i,j} u(x_j) - f(x_i)) = 0 \).

It is important to note that \( u_i \neq u(x_i) \): the first does satisfy \( \sum_{j=1}^{N_h} \omega_{i,j} u_j - f_i = 0 \), but, in general, the evaluations of the unknown \( u \) at the discretization points are such that \( \sum_{j=1}^{N_h} \omega_{i,j} u(x_j) - f_i \neq 0 \). This distinction will be discussed later.

- Finite volume (FV) methods are based on the integration of the equation on control volumes that partition the domain \( \Omega \). These control volumes can, in principle, have any shape (although the analysis of the schemes often imposes restrictions on those shapes). This approach works on equations with conservative form, where the differential term is expressed as \(\nabla \cdot (\dots)\). Here, the numerical unknown \(u_i\) can be interpreted as an approximation of the average of the solution \(u\) on the \(i\)th control volume. The key notion for FV methods is that of numerical flux, which defines a relevant approximation of the values of \((\dots) \cdot \nu\) at the control volume interfaces.

- Finite element (FE) methods use a variational structure, which is not suitable to handle all problems (but which works for equations of the form (2.1)). Typically, the solution of the partial differential equation can be reinterpreted as “finding \(u \in H\), a certain Hilbert space, that satisfies the relation \(a(u, v) = \ell(v)\) for all \(v \in H''\), where \(a\) and \(\ell\) are a bilinear form and a linear form, respectively, both continuous on \(H\). The task involves the construction of a space \(H_h\) of finite dimension \(N_h\), an “approximation” of the original space \(H\). We will solve the problem \(a(\tilde{u}_h, v_h) = \ell(v_h)\) for all \(v_h \in H_h\), since it is a finite-dimensional problem that has a simple matrix expression. For example, we can construct the space \(H_h\) by restricting ourselves to a finite number of Fourier modes (spectral methods) or by considering spaces of piecewise polynomial functions. Here, the convergence evaluation of the method depends on the structure of the form \(a\) and the construction of the approximation space \(H_h\).

In fact, the differences between these methods tend to be smoothed out in modern presentations. The most advanced methods are often “hybrid”, their principles and interpretations can combine several points of view (discontinuous Galerkin (DG) methods (HES 08), residual distribution (RD) methods (ABG 10, ABG 09), etc.). In what follows, it will be necessary to consider the regularity assumptions imposed (sometimes implicitly) on the solution to the original PDE in order to provide the order of convergence for certain numerical methods: in several cases, consistency analysis assumes far more regularity on the solution \(x \mapsto u(x)\) than that which is “naturally” available.

## 2.1.1. The 1D model problem; elements of modeling and analysis

We will focus on mono-dimensional scenarios, \(\Omega = ]0, 1[\), and [2.1] with Dirichlet conditions becomes

\(\lambda u - \frac{d}{dx} \left( k \frac{d}{dx} u \right) = f \quad \text{for } x \in ]0, 1[, \quad u(0) = 0 = u(1)\) [2.2]

with \(k : ]0, 1[ \to \mathbb{R}\) satisfying \(0 < \kappa \le k(x) \le K < \infty\), for all \(x \in ]0, 1[\).

Whenever \(\lambda = 0\), the problem can be triggered by the description of heat fluxes within a rod, represented by the segment \(]0, 1[\). The ends of the bar are kept at a constant temperature, and the units are chosen so that reference temperature is 0. The second member of the equation \(f\) describes the heat sources on the rod and \(x \mapsto k(x) > 0\) is the thermal conductivity coefficient, which depends on the position on the rod if it is composed of a heterogeneous material. If we let \(q(x)\) denote the heat flux in a section of the abscissa \(x \in ]0, 1[\), then between two positions \(x\) and \(x + dx\), the difference in heat fluxes is balanced by the sources

$$
q(x + dx) - q(x) = \int_x^{x+dx} f(y) \, dy.
$$

We describe this relation with \(dx > 0\) and then we let \(dx\) tend to \(0\) to obtain

$$
\lim_{dx \to 0} \frac{q(x + dx) - q(x)}{dx} = \frac{d}{dx}q(x) = \lim_{dx \to 0} \frac{1}{dx} \int_x^{x+dx} f(y) \, dy = f(x)
$$

by the definition of the derivative and using the Lebesgue theorem\(^3\). Equation [2.2] can therefore be obtained using the Fourier law that connects the heat flux with the temperature

$$
q(x) = -k(x) \frac{d}{dx}u(x).
$$

We note that the heat flux is opposite to the variations in temperature: if the temperature is increasing, the heat flux is negative and vice versa. As a result, heat fluxes will heat the cold areas and cool the hot ones.

Before detailing the analysis of equation (2.2), let us make some simple remarks:

- If \(\lambda > 0\), we can always go back to the case of \(\lambda = 1\) by noting that \(v = \lambda u\) satisfies \(v - (k v')' = f\), with \(v(0) = v(1) = 0\).

- If we impose heterogeneous Dirichlet conditions \(u(0) = u_0\) and \(u(1) = u_1\), we can go to the case of [2.2] by modifying the source term. Indeed, we write \(\varphi(x) = \gamma x + \eta\), where \(\gamma\) and \(\eta\) are chosen such that \(\varphi(0) = u_0\) and \(\varphi(1) = u_1\). In other words, we have \(\varphi(x) = (u_1 - u_0)x + u_0\). Let \(v : x \mapsto v(x) = u(x) - \varphi(x)\). This function satisfies \(v(0) = v(1) = 0\) and \(\lambda v - (kv')' = \lambda u - (ku')' - (\lambda \varphi - (k\varphi')') = f - \lambda \varphi + (u_1 - u_0)k'\).

- It is very important to distinguish between the Cauchy problem for the ordinary differential equation

$$
\lambda u - \frac{d}{dx}(k \frac{d}{dx}u) = f, \quad \text{given } u(0) \text{ and } \frac{d}{dx}u(0),
$$
