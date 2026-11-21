may not be accomplished with standard integral calculus techniques. One possible approach, for the one-dimensional case, could be to approximate those integrals. We will instead focus on methods that are based on the partial differential equation, which can be extended to the multidimensional case. Nevertheless, in some simple cases, we have an explicit formula for the solution. For instance, for \(k(x) = 1, f(x) = 1\), we find \(u(x) = \frac{x(1-x)}{2}\).

+   - Let us finish this list of commentaries by describing a method, for the one-dimensional case, which allows us to also ensure the existence of a solution to the problem

\(-\frac{d}{dx}\left(k(x)\frac{d}{dx}u\right) = f(x)\) [2.5]

with the boundary condition

\(u(0) = 0, \quad u(1) = 0,\) [2.6]

and also to calculate an approximation to this solution. This approach provides the opportunity to distinguish between the Cauchy problem and the boundary value problem. We begin by focusing on the Cauchy problem where [2.5] is completed by initial data at \(x=0\) (considered as a “time” variable)

\(u(0) = 0, \quad \frac{d}{dx}u(0) = \alpha.\)

It is a second-order differential equation, which can be rewritten as a first-order system

\(\frac{d}{dx}\binom{u}{v} = \left(\begin{array}{cc} 0 & 1 \\ 0 & -k'/k \\ \end{array}\right) \binom{u}{v} + \binom{0}{-f/k}\)

assuming here that \(k\) is \(C^1\) and \(f\) is continuous. The Cauchy–Lipschitz theorem ensures the existence and uniqueness of the solution, which we denote by \(x \mapsto u_\alpha(x)\), of problem [2.5]–[2.6]. As shown above, we have the formula

\(u_\alpha(x) = \int_0^x \frac{1}{k(y)} \left( k(0)\alpha - \int_0^y f(z) dz \right) dy.\) [2.7]

In particular, we have

\(u_\alpha(1) = \int_0^1 \frac{1}{k(y)} \left( k(0)\alpha - \int_0^y f(z) dz \right) dy.\)

The function \(\alpha \mapsto u_\alpha(1)\) is affine. It follows by the intermediate value theorem that there exists a unique \(\alpha_0 \in \mathbb{R}\), such that \(u_{\alpha_0}(1) = 0\).