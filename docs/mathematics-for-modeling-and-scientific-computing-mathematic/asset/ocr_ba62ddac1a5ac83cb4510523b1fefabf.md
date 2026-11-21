# PROPOSITION 3.1.– If \( u_{\text{init}} \ge 0 \) and \( f \ge 0 \) then \( u \ge 0 \).

If \( f = 0 \), \( t \mapsto u(t, \cdot) \) is continuous over \( [0, \infty) \) with values within \( L^2(\mathbb{R}) \) and we even obtain \( u \in C^\infty(]t, T[ \times \mathbb{R}) \) for all \( 0 < t < T < \infty \).

# NOTE 3.1.– The analysis of diffusion–reaction problems, of the type

```
\(\partial_t u = \partial_{xx}^2 u + F(u)\)
```

can prove to be surprising. An iterative scheme can show, with the help of Banach’s theorem, the existence and uniqueness of a solution defined over a sufficiently short interval of time. However, we could convince ourselves that in such problems, there is a competition between the regularizing effect of the heat equation \(\partial_t u = \partial_{xx}^2 u\) and the “explosive” effect of the ODE \( u'(t) = F(u(t)) \). More information on this fascinating topic can be found in [GIG 85, WEI 85] and, more recently, [MER 98].

The numerical analysis of this equation combines both the difficulties of the stationary problems (the choice of infinite-dimensional norms) and the stability issues related to temporal evolution. The simplest scheme that we can imagine depends upon an explicit Euler-type discretization for the time derivative and a finite difference discretization, with a uniform mesh of step size \( \Delta x > 0 \), for the diffusion operator \( \partial_{xx}^2 \). We thus define a sequence \( u_j^n \) by

```
\( u_j^0 = u_{\text{init}}(j\Delta x), \quad u_j^{n+1} = u_j^n + \kappa \frac{\Delta t}{\Delta x^2}(u_{j+1}^n - 2u_j^n + u_{j-1}^n) + f_j^{n+1}, \)
```

with \( f_j^{n+1} = f((n+1)\Delta t, j\Delta x) \).

# LEMMA 3.1.– We define the consistency error of scheme [3.2] as

```
\(\varepsilon_j^{n+1} = \frac{u((n+1)\Delta t, j\Delta x) - u(n\Delta t, j\Delta x)}{\Delta t} - \kappa \frac{u(n\Delta t, (j+1)\Delta x) - 2u(n\Delta t, j\Delta x) + u(n\Delta t, (j-1)\Delta x)}{\Delta x^2} - f((n+1)\Delta t, j\Delta x)\)
```

\( (t, x) \mapsto u(t, x) \) being the solution of [3.1]. Hence, there exists a constant \( C > 0 \), such that

```
\( |e_j^n| \le C(\Delta t + \Delta x^2). \)
```