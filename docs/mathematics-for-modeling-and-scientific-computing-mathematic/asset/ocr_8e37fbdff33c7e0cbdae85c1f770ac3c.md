where \(\lambda \ge 0, f\) is given, let us say in \(L^2(\Omega)\), and the function \(k : x \in \Omega \mapsto k(x) \in \mathcal{M}_N(\mathbb{R})\) is such that there exist \(\kappa, K > 0\) satisfying and for all \(x \in \Omega \xi \in \mathbb{R}^N\)

\(k(x)|\xi \cdot \xi| \ge k|\xi|^2, \quad |k(x)|\xi| \le K|\xi|.\)

When \(\lambda = 0\), equation [2.1] is known as the *Poisson equation* (which is non-homogeneous when the coefficient \(k\) varies as a function of the position \(x\)). We use the following differential operators:

+   - gradient: for a function \(u : x \in \mathbb{R}^D \mapsto u(x) \in \mathbb{R}\), \(\nabla u(x)\) is the vector of \(\mathbb{R}^D\) whose components are the partial derivatives \(\frac{\partial u}{\partial x_j}(x)\);

+   - divergence: for a function \(V : x \in \mathbb{R}^D \mapsto V(x) = (V_1(x), \dots, V_D(x)) \in \mathbb{R}^D\), \(\nabla \cdot V(x)\) is the scalar \(\sum_{j=1}^D \frac{\partial}{\partial x_j} V_j(x)\). (This is the trace of the Jacobian matrix of \(V\) evaluated at \(x\).)

In components, equation [2.1] is written as \(\lambda u - \sum_{i,j=1}^D \frac{\partial}{\partial x_i} \left( k_{ij}(x) \frac{\partial}{\partial x_j} u \right) = f\). An interesting particular case assumes \(k(x) = k\mathbb{I}\), with \(k > 0\); then the equation becomes

\(\lambda u - k\Delta u = f\)

where \(\Delta\) represents the (*Laplace*) differential operator

\(\Delta u(x) = \left( \frac{\partial^2 u}{\partial x_1^2} + \dots + \frac{\partial^2 u}{\partial x_D^2} \right)(x).\)

The problem is completed by prescribing conditions on the boundary \(\partial \Omega\). We consider the specific cases of:

+   - (homogeneous) Dirichlet conditions: \(u|_{\partial \Omega} = 0\);

+   - (homogeneous) Neumann conditions: \(k \partial_\nu u|_{\partial \Omega} = k \nabla u \cdot \nu|_{\partial \Omega} = 0\), where we recall that \(\nu(x)\) denotes the unitary outward vector normal to \(\partial \Omega\) at the point \(x \in \partial \Omega\).

The direct use of general functional analysis theorems together with the set up of an appropriate framework ensures the existence and uniqueness of the solution of [2.1]. More precisely, the Lax–Milgram theorem (see [GOU 11, corollary 5.27]) guarantees that, for all \(\lambda \ge 0\) with Dirichlet conditions, or for all \(\lambda > 0\) with Neumann conditions, [2.1] has a unique solution \(u \in L^2(\Omega)\), with \(\nabla_x u \in L^2(\Omega)\). Additionally, if such data, coefficients and second members, are more regular, \(k \in C^m(\Omega)\), and \(f\) is such that for each \(D\)-upleet \(\alpha = (\alpha_1, \dots, \alpha_D) \in \mathbb{N}^D\) with \(|\alpha| = \alpha_1 + \dots + \alpha_D \le m\), \(\partial^\alpha f = \partial_{x_1}^{\alpha_1} \dots \partial_{x_D}^{\alpha_D} f \in L^2(\Omega)\), then the solution \(u\) satisfies \(\partial^\alpha u \in L^2(\Omega)\) for each \(D\)-upleet of length \(|\beta| \le m + 2\) (see [EVA 98, Chapter 6.3]). Finally, we can