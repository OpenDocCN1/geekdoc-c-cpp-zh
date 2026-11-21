![](bbox=[0.25, 0.13, 0.75, 0.4])

# Figure 2.19. Example 3: error curve in \( L^\infty \) norm for the FE method on a regular grid (log-log scale, lines with slopes 1 [green] and 2 [blue]). For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

We construct an approximation of the form \( u^{(N)}(x) = \sum_{j=0}^N u_j^{(N)} e_j(x) \) by defining the coefficients \( u_j^{(N)} \) as solutions to the linear system

```
\(\sum_{j=0}^N \int_0^1 k(x) u_j^{(N)} \frac{d}{dx} e_j(x) \frac{d}{dx} e_k(x) \, dx = \int_0^1 f(x) e_k(x) \, dx \text{ for all } k \in \{1, ..., N\}.\)
```

Therefore, \( u^{(N)} \) is the projection of \( u \) onto \( V^{(N)} = \text{Span}\{x \mapsto e_n(x), n \in \{1, ..., N\}\} \) for the scalar product defined by

```
\( a(u, v) = \int_0^1 k(x) \frac{d}{dx} u(x) \frac{d}{dx} v(x) \, dx. \)
```

Note that \( (u, v) \mapsto a(u, v) \) is well defined on the set \( \mathscr{C} = \{u \in C^1([0, L]), u(0) = 0 = u(L)\} \); it is a symmetric form on that set. Moreover, the quadratic form \( u \mapsto a(u, u) \) is positive definite on \( \mathscr{C} \). We therefore have pre-Hilbertian space. Finally, \( V^{(N)} \) is a finite-dimensional subspace, so it is complete for the norm defined by \( a \). We have \( a(u, e_k) = \int_0^1 f(x) e_k(x) \, dx \), so \( a(u^{(N)} - u, v) = 0 \) for all \( v \in V^{(N)} \), which, indeed, characterizes \( u^{(N)} \) as the