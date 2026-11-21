

![](img/37e215dcb7e89ca3a6f4fef860ad1174_250_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_250_1.png)

**Figure 2.36.** Optimal configuration determined by the gradient algorithm

In other words, X(t, x0) ∈ R^N is the position in time t >= 0 of a particle responding to the velocity field u, which starts at an instant t = 0 at the position x0 ∈ R^N. We fix a domain D0 and for t > 0 we let D(t) denote its image at instant t

D(t) = {X(t, x0), x0 ∈ D0},

(see Figure 2.37). We consider the volume

V(t) = ∫_{D(t)} dx.

With the change of variable x = X(t, x0), we have

d/dt V(t) = d/dt (∫_{D0} |det(A(t, x0))| dx0) = ∫_{D0} d/dt |det(A(t, x0))| dx0

where A(t, x0) denotes the Jacobian matrix of that change of variables, that is, A_ij(t, x0) = ∂X_i/∂x_j(t, x0). For t = 0, we have A(0, x0) = I, so det(A(t, x0)) remains positive for all times. Now, we have

det(A + H) = det(A(I + A^-1 H)) = det(A) det(I + A^-1 H) = det(A)(1 + Tr(A^-1 H) + ||H|| ε(H)) where $\lim_{||H||\to 0} \epsilon(H) = 0$. We must therefore evaluate

$$\frac{d}{dt} \det A(t, x_0) = \det(A(t, x_0)) \text{Tr} \left( A(t, x_0)^{-1} \frac{d}{dt} A(t, x_0) \right).$$

Returning to the differential system, we realize that

$$\frac{d}{dt} \frac{\partial}{\partial x_{0_i}} X_i(t, x_0) = \sum_{\ell=1}^N (\partial_\ell u_i)(t, X(t, x_0)) \frac{\partial}{\partial x_{0_\ell}} X_\ell(t, x_0),$$

with $\frac{\partial}{\partial x_{0_i}} X_i(0, x_0) = \mathbb{I}$. In the matrix form, this can be represented as

$$\frac{d}{dt} A(t, x_0) = \nabla u(t, X(t, x_0)) A(t, x_0),$$

with $A(0, x_0) = \mathbb{I}$, where $\nabla u$ is the Jacobian matrix of $u$. It follows that

$$\begin{aligned} \frac{d}{dt} \det A(t, x_0) &= \det(A(t, x_0)) \text{Tr} \left( A(t, x_0)^{-1} \nabla u(t, X(t, x_0)) A(t, x_0) \right) \\ &= \det(A(t, x_0)) \text{Tr} (\nabla u(t, X(t, x_0))) \\ &= \det(A(t, x_0)) \text{div}(u)(t, X(t, x_0)). \end{aligned}$$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_251_0.png)

**Figure 2.37.** Evolution of the domain $D_0$

We conclude that

$$\frac{d}{dt} \mathscr{V}(t) = \int_{D_0} \det(A(t, x_0)) \text{div}(u)(t, X(t, x_0)) dx_0 = \int_{D(t)} \text{div}(u)(t, x) dx$$

using the change of variables $x = X(t, x_0)$, $\mathrm{d}x = \det(A(t, x_0)) \, \mathrm{d}x_0$. Therefore, when the field $u$ is such that $\div(u) = 0$, the volume $\mathcal{V}(t)$ remains constant, although the shape of the domain may indeed change throughout time.

We can determine explicitly some specific solutions for this problem. We assume that fluid is subject to the effects of gravity, which act in the direction of $x$ (which is the “vertical” direction): $F(x, y) = -g$, $G(x, y) = 0$, is constant. Moreover, the fluid flows between two plates with coordinates $y = 0$ and $y = L$. We seek a solution in the form of functions independent of the variable $x$. We thus obtain

\begin{cases}
0 - \nu U''(y) = -g, \\
P'(y) - \nu V''(y) = 0, \\
V''(y) = 0.
\end{cases}

These equations are completed by the boundary conditions

$U(0) = U(L) = 0 = V(0) = V(L)$,

which express the fact that the fluid adheres to the walls of the domain in which it flows. It follows that $V(y) = 0$, $P(y) = P \in \mathbb{R}$ is constant, and $U$ is shaped like the parabola given by

$U(y) = \frac{g}{2\nu} y(y - L)$.

This situation is known as a *Poiseuille flow*. In practice, we can only seldom identify explicit situations of this kind and the use of numerical simulations is inevitable when trying to describe flows. We are therefore led to search for a relevant definition of approximated solutions. The analysis of problem [2.39]-[2.40] and its approximations calls for the use of fairly sophisticated functional tools. We will limit ourselves to studying a simplified version of the problem, inspired by [JOI 02], which deals with the most important challenges of the problem (the reader may refer to Part 1 of [TAR 82] for an introduction to the analysis methods for the Stokes and Navier-Stokes equations, or [BOY 06] for a more detailed and advanced treatment).

Henceforth, we will assume that the flow occurs within the domain $[0, L] \times [0, 2\pi]$ and that boundary conditions are of the form

$$
\begin{aligned}
U(0, y) = U(L, y) = 0, \quad V(0, y) = V(L, y), \\
U(x, 0) = U(x, 2\pi) = 0, \quad \partial_y V(x, 0) = \partial_y V(x, 2\pi) = 0.
\end{aligned}
$$

![](img/37e215dcb7e89ca3a6f4fef860ad1174_253_0.png)

**Figure 2.38.** Velocity profile for a Poiseuille flow

We also assume that the force terms are of the form

$F(x, y) = f(x) \sin(ky), \quad G(x, y) = g(x) \cos(ky), \quad k \in \mathbb{N} \setminus \{0\}.$

We are looking for solutions that can be expressed in the same form

$U(x, y) = u(x) \sin(ky), \quad V(x, y) = v(x) \cos(ky), \quad P(x, y) = p(x) \sin(ky).$

Thus, equations [2.39]-[2.40] give

\left\{\begin{aligned} \frac{d}{dx} p + \nu \left( k^2 - \frac{d^2}{dx^2} \right) u &= f, \\ kp + \nu \left( k^2 - \frac{d^2}{dx^2} \right) v &= g, \\ \frac{d}{dx} u - kv &= 0, \end{aligned}\right. \quad \text{[2.41]}

with the boundary conditions \(u(0) = u(L) = 0 = v(0) = v(L)\). Let \(\phi, \psi\) be regular functions, for example \(C_c^\infty([0, 1])\). Using integration by parts, we obtain, with \((u, v, p)\) being a solution of [2.41]:

\nu \int_0^L \left( k^2 (\phi u + \psi v) + \frac{d}{dx} u \frac{d}{dx} \phi + \frac{d}{dx} v \frac{d}{dx} \psi \right) dx \\ + \int_0^L \left( \frac{d}{dx} p \phi + k p \psi \right) dx = \int_0^L (f \phi + g \psi) dx

Note that if \( x \mapsto (\phi(x), \psi(x)) \) satisfies the incompressibility constraint \( \frac{d}{dx}\phi - k\psi = 0 \) and equals zero at \( x=0 \) and \( x=L \), then we obtain

\(\int_0^L \left( \frac{d}{dx} p \phi + k p \psi \right) dx = \int_0^L p \left( - \frac{d}{dx} \phi + k \psi \right) dx = 0.\)

These remarks motivate us to introduce the following functional framework. We write

\( H^1_{0,k} = \left\{ x \in [0, L] \mapsto (u(x), v(x)), u, v \in L^2([0, L]), \frac{d}{dx} u, \frac{d}{dx} v \in L^2([0, L]), \right. \)
\( \left. u(0) = u(L) = 0 = v(0) = v(L), \frac{d}{dx} u - kv = 0 \right\} \).

We equip this space with the usual norm \( H^1 \). It is indeed a closed subspace of \( H^1_0 \times H^1_0([0, L]) \). On this space, we define

\( a(u, v; \phi, \psi) = \nu \int_0^L \left( k^2(u\phi + v\psi) + \frac{d}{dx} u \frac{d}{dx} \phi + \frac{d}{dx} v \frac{d}{dx} \psi \right) dx \)

and

\( \ell(\phi, \psi) = \int_0^L (f\phi + g\psi) \, dx. \)

It is clear that \( a \) is a continuous and coercive bilinear form on \( H^1_{0,k} \) and \( \ell \) is a continuous linear form on \( H^1_{0,k} \) since \( f, g \in L^2([0, L]) \). From the Lax–Milgram theorem, we can infer that:

### THEOREM 2.1.6. For all \( f, g \in L^2([0, L]) \), there exists a unique element \( (u, v) \in H^1_{0,k} \), such that \( a(u, v; \phi, \psi) = \ell(\phi, \psi) \) for all \( (\phi, \psi) \in H^1_{0,k} \).

In this formulation, the pressure \( p \) disappears! In fact, it is constrained in the definition of the functional framework. Allowing us to realize another integration by parts (which is, in fact, not correct because we cannot be sure that \( \frac{d^2}{dx^2} u \) and \( \frac{d^2}{dx^2} v \) are in \( L^2 \)), the relation \( a(u, v; \phi, \psi) = \ell(\phi, \psi) \) means that the vector

\(\begin{pmatrix} W \\ Z \end{pmatrix} = \begin{pmatrix} \nu k^2 u - \nu \frac{d^2}{dx^2} u - f \\ \nu k^2 v - \nu \frac{d^2}{dx^2} v - g \end{pmatrix}\) [2.42]

satisfies

\(\int_0^L \begin{pmatrix} W \\ Z \end{pmatrix} \cdot \begin{pmatrix} \phi \\ \psi \end{pmatrix} \, dx = 0\) [2.43] for every vector-valued test function \((\phi, \psi)\) that satisfies the constraint \(\frac{d}{dx} \phi - k \psi = 0\). The challenge is to identify the set of vectors \((W, Z)\) that satisfy this orthogonality property. Therefore, if we have \(W(x) = \frac{d}{dx} p(x)\) and \(Z(x) = kp(x)\) for a certain scalar function \(x \mapsto p(x)\), then, as seen above, (2.43) is satisfied by all \((\phi, \psi) \in H^1_{0,k}\). We will provide arguments to support the claim that it is the only possible solution, although the functional framework required for a full proof is quite elaborate.

### LEMMA 2.10 (Hodge decomposition). Let \(U, V \in L^2(0, L)\). Then, there exist functions \(p \in H^1(0, L), R, S \in L^2(0, L)\), such that \(U = \frac{d}{dx} p + R, V = kp + S\) and for all \(\phi \in H^1(0, L)\), we have \(\int_0^L (R \frac{d}{dx} \phi + Sk \phi) \, dx = 0\).

**Proof.** If all the functions are regular and the proposed decomposition holds, then we obtain the following equation defining p:

\(-\frac{d}{dx} U + kV = -\frac{d^2}{dx^2} p + k^2 p - \frac{d}{dx} R + kS = -\frac{d^2}{dx^2} p + k^2 p.\)

This suggests a definition for p as a solution to the variational problem \(\hat{a}(p, \phi) = \hat{\ell}(\phi)\), with

\(\hat{a}(p, \phi) = \int_0^L (k^2 p \phi + \frac{d}{dx} p \frac{d}{dx} \phi) \, dx, \quad \hat{\ell}(\phi) = \int_0^L (U \frac{d}{dx} \phi + kV \phi) \, dx,\)

for all \(\phi \in H^1(0, L)\). The Lax-Milgram theorem ensures the existence and uniqueness of a solution \(p \in H^1(0, L)\) (if \(k=0\), uniqueness is guaranteed by further assuming that \(\int_0^L p \, dx = 0\)). Implicitly, we therefore impose the Neumann condition for p. We then write \(R = U - \frac{d}{dx} p\) and \(S = V - kp\), which are both elements of \(L^2(0, L)\). By definition, we have

\(\int_0^L (R \frac{d}{dx} \phi + kS \phi) \, dx = \int_0^L (U \frac{d}{dx} \phi + kV \phi) \, dx - \int_0^L (\frac{d}{dx} p \frac{d}{dx} \phi + k^2 p \phi) \, dx = 0.\)

This decomposition is, in fact, unique. Indeed, if there are two such decompositions \(U = \frac{d}{dx} p + R = \frac{d}{dx} q + R'\) and \(V = kp + S = kq + S'\), then \(\pi = p - q, \rho = R - R'\) and \(\sigma = S - S'\) satisfy \(\frac{d}{dx} \pi + \rho = 0 = k\pi + \sigma\). Moreover, the relation \(\int_0^L (\frac{d}{dx} \pi \phi + \sigma k \phi) \, dx = 0\) is satisfied for all \(\phi \in H^1(0, L)\). However, this can be rewritten as \(\hat{a}(\pi, \phi) = 0\). It follows that \(\pi = 0\) and then \(\pi = \sigma = 0\). \(\square\)

### NOTE 2.9. Throughout this discussion, the crucial point, which allows us to extend the argument to higher dimensions, is the duality between gradient and divergence.

