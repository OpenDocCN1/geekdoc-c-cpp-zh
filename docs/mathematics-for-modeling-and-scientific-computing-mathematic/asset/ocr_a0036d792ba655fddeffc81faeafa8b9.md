We use the change of variables \(X = x + ct, T = x - ct\) whose Jacobian is

\(\begin{pmatrix} \partial_x X & \partial_t X \ \partial_x T & \partial_t T \end{pmatrix} = \begin{pmatrix} 1 & c \ 1 & -c \end{pmatrix}\)

such that \(\mathrm{d}X \mathrm{d}T = 2c \mathrm{d}x \mathrm{d}t\). We also introduce \(\psi(T, X) = \varphi(t, x)\), which satisfies

\(\partial_t \varphi(t, x) = \partial_t X \partial_X \psi(T, X) + \partial_t T \partial_T \psi(T, X)\)
\(= c \partial_X \psi(T, X) - c \partial_T \psi(T, X),\)
\(\partial_x \varphi(t, x) = \partial_x X \partial_X \psi(T, X) + \partial_x T \partial_T \psi(T, X)\)
\(= \partial_X \psi(T, X) + \partial_T \psi(T, X),\)

and \((\partial_t - c \partial_x)\varphi(t, x) = -2c \partial_T \psi(T, X)\). We thus arrive at

\(\langle (\partial_{tt}^2 - c^2 \partial_{xx}^2) u, \varphi \rangle = 4c^2 \int\int_{\mathbb{R} \times \mathbb{R}} [cg'(X) + h(X)] \partial_T \psi(T, X) \mathrm{d}X \mathrm{d}T\)
\(= 4c^2 \int_{\mathbb{R}} [cg'(X) + h(X)] \left( \int_{\mathbb{R}} \partial_T \psi(T, X) \mathrm{d}T \right) \mathrm{d}X = 0,\)

using the fact that \(\psi\) also has compact support. We have shown that \(u\) is a solution of [3.39]. Finally, we remark that

if \(\text{supp}(g), \text{supp}(h) \subset [-R, R]\), then \(\text{supp}(u(t, \cdot)) \subset [-R - c|t|, R + c|t|]\). [3.41]

This fundamental property indicates that the wave equation propagates information at a finite speed (like the transport equation and unlike the heat equation).

Now assume that we have two solutions of [3.39], in the weak sense studied previously. Then, their difference \(v(t, x) \in C^1(\mathbb{R} \times \mathbb{R})\) satisfies [3.39] with \(g = 0 = h\). We shall show that \(v\) is identically zero. Let us have fixed \(T \in \mathbb{R}\) and \(\zeta \in C_c^\infty(\mathbb{R})\). We set

\(\psi(t, x) = \frac{1}{2c} \int_{x-c(T-t)}^{x+c(T-t)} \zeta(y) \mathrm{d}y.\)

In other words, \(\psi \in C^\infty(\mathbb{R} \times \mathbb{R})\) is a solution of \((\partial_{tt}^2 - c^2 \partial_{xx}^2) \psi = 0, \psi(T, x) = 0\) and \(\partial_t \psi(T, x) = \zeta(x)\). We set

\(I(t) = \int_{\mathbb{R}} \partial_t v(t, x) \psi(t, x) \mathrm{d}x - \int_{\mathbb{R}} v(t, x) \partial_t \psi(t, x) \mathrm{d}x.\)