
The continuity in time for values in $L^1$ is demonstrated by a change in variables and by invoking the Lebesgue theorem. Indeed, we write the following inequalities:

```
\(\int_\mathbb{R} |u(t, x) - u(t_0, x)| \, dx\)
\(= \int_\mathbb{R} |u_\text{init}(X(0; t, x))J(0; t, x) - u_\text{init}(X(0; t_0, x))J(0; t_0, x)| \, dx\)
\(\le \int_\mathbb{R} |u_\text{init}(X(0; t, x)) - u_\text{init}(X(0; t_0, x))|J(0; t, x) \, dx\)
\(+ \int_\mathbb{R} |u_\text{init}(X(0; t_0, x))| \left| \frac{J(0; t, x)}{J(0; t_0, x)} - 1 \right| J(0; t_0, x) \, dx\)
\(\le \int_\mathbb{R} |u_\text{init}(y) - u_\text{init}(X(0; t_0, X(t; 0, y)))| \, dy\)
\(+ \int_\mathbb{R} |u_\text{init}(y)| \left| \frac{J(0; t, X(t_0; 0, y))}{J(0; t_0, X(t_0; 0, y))} - 1 \right| \, dy.\)
[3.18]
```

We thus recall that, for fixed $t_0$ and $y$, on the one hand, we have

```
\(\lim_{t \to t_0} X(0; t_0, X(t; 0, y)) = X(0; t_0, X(t_0; 0, y)) = X(0; 0, y) = y\)
```

and, on the other hand, we can establish that

```
\(\lim_{t \to t_0} J(0; t, X(t_0; 0, y)) = \lim_{t \to t_0} \exp \left( \int_{t_0}^t (\partial_x a)(\sigma, X(\sigma; t, X(t_0; 0, y))) \, d\sigma \right)\)
\(= \exp \left( \int_{t_0}^0 (\partial_x a)(\sigma, X(\sigma; t_0, X(t_0; 0, y))) \, d\sigma \right)\)
\(= J(0; t_0, X(t_0; 0, y))\)
\(= \exp \left( \int_{t_0}^0 (\partial_x a)(\sigma, X(\sigma; 0, y)) \, d\sigma \right) = \frac{1}{J(t_0; 0, y)}.\)
```

Thus, the integrands in [3.18] do indeed tend towards 0 as \(t \to t_0\). Furthermore, while \(t_0 \in \mathbb{R}\) is fixed, when \(t\) varies within, for example, \([t_0 - 1, t_0 + 1]\) and \(y\) within a compact \(K\) of \(\mathbb{R}\) (as it happens, the support of \(u_\text{init}\)), the quantity \(\frac{J(0; t, X(t_0; 0, y))}{J(0; t_0, X(t_0; 0, y))} = J(0; t, X(t_0, 0, y))J(t_0, 0, y)\) is bounded by a constant (which depends upon the compact \(K\)). Finally, \(\{y \in \mathbb{R}, X(0; t, X(t; 0, y)) \in K, t_0 - 1 \le t \le t_0 + 1\} = \{y \in \mathbb{R}, X(t, 0, y) \in X(t_0; 0, K), t_0 - 1 \le t \le t_0 + 1\} = \{X(0; t, X(t_0, 0, K)), t_0 - 1 \le t \le t_0 + 1\}\) is again a compact set of \(\mathbb{R}\). These remarks ensure the domination required to be able to conclude with the Lebesgue theorem and we deduce from this that [3.17] is satisfied for continuous \(u_{\text{init}}\) with compact support, and hence finally for \(u_{\text{init}} \in L^1(\mathbb{R})\).

We then show that \(u\) is a weak solution by calculating

```
\int_0^\infty \int_\mathbb{R} u(t,x) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t,x)) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(X(0; t, x)) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t, x)) J(0; t, x) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(y) (\partial_t \phi(t, X(t; 0, y)) + a(X, X(t; 0, y)) \partial_x \phi(t, X(t; 0, y))) \, dy \, dt
= \int_\mathbb{R} u_{\text{init}}(y) \left( \int_0^\infty \frac{d}{dt} [\phi(t, X(t; 0, y))] \, dt \right) dy
= \int_\mathbb{R} u_{\text{init}}(y) \phi(0, y) \, dy.
```

To demonstrate the uniqueness, we must prove that if \(u\) satisfies the weak formulation with \(u_{\text{init}} = 0\) then \(u\) is null almost everywhere. This conclusion is based upon a duality argument, sometimes referred to as the Holmgren method. Let \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\), such that \(\psi(t, \cdot) = 0\) for \(t \ge T\). We solve \(\partial_t \phi + a \partial_x \phi = \psi\) with the final data \(\phi|_{\sigma=T} = 0\). More precisely, by integrating along the characteristics, we obtain

```
\phi(t,x) = \int_t^T \psi(\sigma, X(\sigma; t, x)) d\sigma \in C_c^1([0, +\infty) \times \mathbb{R}).
```

We can then use this test function in the weak form, which leads to

```
\int_0^\infty \int_\mathbb{R} u(t,x) \psi(t,x) dx dt = 0.
```

With this having been satisfied for all \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\), we conclude from this that \(u(t,x) = 0\) almost everywhere. \(\square\)

## 3.2.3. Upwinding principles: upwind scheme

As we had mentioned previously, the construction of a numerical scheme for [3.13] seeks to "copy" the mass balance over the control volumes. The difficulty therefore lies in defining an appropriate approximation of the flux over the interface \(x_{j+1/2}\). The upwind flux will look for the information where it comes from, with regard to the equation: from the left if \(a(t,x) \ge 0\), and from the right if \(a(t,x) \le 0\). The scheme is thus adapted to the direction of information propagation by setting

\(F_j^{n+1/2} = \begin{cases} a(t^n, x_{j+1/2}) U_{j+1}^n & \text{if } a(t^n, x_{j+1/2}) \le 0, \\ a(t^n, x_{j+1/2}) U_j^n & \text{if } a(t^n, x_{j+1/2}) \ge 0, \end{cases} \quad [3.19]\)

### LEMMA 3.4.

The upwind scheme (3.19) preserves the positivity under the CFL condition \(||a||_\infty \frac{\Delta t}{\Delta x} \le 1/2\): if \(u_j^n \ge 0\) for all \(j\), then \(u_j^n \ge 0\) for all \(n,j\).

### PROOF.

By linearity, it suffices to prove that \(u_j^{n+1}\) remains positive when \(u_{j-1}^n, u_j^n, u_{j+1}^n\) are positive. We set \(a_{j+1/2}^n = a(t^n, x_{j+1/2})\). We recall the notation

\([a]_+ = \max(a,0) = \frac{a+|a|}{2}, \quad [a]_- = \min(a,0) = \frac{a-|a|}{2},\)

such that \(a = [a]_+ + [a]_-\) and \(|a| = [a]_+ - [a]_-\). The scheme is expressed as

\(u_j^{n+1} = u_j^n - \frac{\Delta t}{h_j} \left( [a_{j+1/2}^n]_+ u_j^n + [a_{j+1/2}^n]_- u_{j+1}^n - [a_{j-1/2}^n]_+ u_{j-1}^n - [a_{j-1/2}^n]_- u_j^n \right)\)
\(= u_j^n \left( 1 - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_+ + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_- \right) - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_- u_{j+1}^n + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_+ u_{j-1}^n.\)

The terms involving \(u_{j-1}^n\) and \(u_{j+1}^n\) contribute positively. Moreover, we have

\(0 \le [a_{j+1/2}^n]_+ + [a_{j-1/2}^n]_- \le 2 ||a||_\infty.\)

Thus, the CFL constraint ensures that

\(\left( 1 - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_+ + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_- \right) \ge 0,\)

which thus implies that \(u_j^{n+1} \ge 0\).

### NOTE 3.4.

The proof shows that, in the specific case where the velocity \(a\) has constant sign, the upwind scheme is \(L^\infty\)-stable under CFL \(||a||_\infty \frac{\Delta t}{\Delta x} \le 1\). In this case, we show in fact that if \(m \le u_j^n \le M\) for all \(j\), then \(m \le u_j^n \le M\) for all \(n,j\), as for the continuous problem. When the sign of \(a\) is variable, the condition that guarantees the preservation of positivity is slightly more restrictive.

## 3.2.4. Linear transport at constant speed: analysis of FD and FV schemes

In this section, we describe the particular case where the velocity \(a(t, x) = c \in \mathbb{R}\) is constant. The solution of [3.13] is thus simply

\(u(t, x) = u_{\text{init}}(x - ct)\).

Of course, with the solution being explicitly known, the numerical simulation of this problem is of little interest in itself. However, the detailed analysis of this simple case and the direct comparison between numerical solutions and the exact solution uncovers certain guiding principles which will govern the design of numerical methods for more complex problems.

From a finite difference perspective, the unknown value \(\hat{u}_j^n\) is interpreted as an approximation of \(u(n\Delta t, x_j)\). It seems quite natural, to start with, to use an Euler scheme with centered discretization for the spatial variable:

\(\frac{\hat{u}_j^{n+1} - \hat{u}_j^n}{\Delta t} = -c \frac{\hat{u}_{j+1}^n - \hat{u}_{j-1}^n}{x_{j+1} - x_{j-1}}.\) [3.20]

In this context, the FD-upwind scheme takes the form

\(\frac{\hat{u}_j^{n+1} - \hat{u}_j^n}{\Delta t} = \left\{ \begin{array}{ll} -c \frac{\hat{u}_j^n - \hat{u}_{j-1}^n}{h_{j-1/2}} & \text{if } c > 0, \\ -c \frac{\hat{u}_{j+1}^n - \hat{u}_j^n}{h_{j+1/2}} & \text{if } c < 0. \end{array} \right.\) [3.21]

We will note the difference with the FV-upwind scheme, which uses the same formulae but where \(h_j = x_{j+1/2} - x_{j-1/2}\) replaces \(h_{j+1/2} = x_{j+1} - x_j\) (see [3.12]). The two schemes match, however, in the case of a uniform mesh of constant mesh size \(h\). The first element of analysis in these finite difference schemes lies in the concept of consistency, which generalizes the definition introduced in lemma 3.1.

### DEFINITION 3.3.

We say that a scheme

\(u_j^{n+1} = \Phi(\Delta t, u_{j-k}^n, \dots, u_{j+k}^n, h_{j-k+1/2}, \dots, h_{j+k+1/2})\)

is consistent (in the sense of finite differences) with an equation (E), if, given \(u: (t, x) \mapsto u(t, x)\) a regular solution of (E), then the sequence defined by

\(e_j^n = \frac{u(t^{n+1}, x_j) - \Phi(\Delta t, u(t^n, x_{j-k}), \dots, u(t^n, x_{j+k}), h_{j-k+1/2}, \dots, h_{j+k+1/2})}{\Delta t}\)
