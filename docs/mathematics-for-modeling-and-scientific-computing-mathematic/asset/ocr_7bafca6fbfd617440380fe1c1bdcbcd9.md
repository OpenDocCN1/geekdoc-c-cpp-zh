theorem and we deduce from this that [3.17] is satisfied for continuous \(u_{\text{init}}\) with compact support, and hence finally for \(u_{\text{init}} \in L^1(\mathbb{R})\).

We then show that \(u\) is a weak solution by calculating

```
\int_0^\infty \int_\mathbb{R} u(t,x) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t,x)) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(X(0; t, x)) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t, x)) J(0; t, x) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(y) (\partial_t \phi(t, X(t; 0, y)) + a(X, X(t; 0, y)) \partial_x \phi(t, X(t; 0, y))) \, dy \, dt
= \int_\mathbb{R} u_{\text{init}}(y) \left( \int_0^\infty \frac{d}{dt} [\phi(t, X(t; 0, y))] \, dt \right) dy
= \int_\mathbb{R} u_{\text{init}}(y) \phi(0, y) \, dy.
```

To demonstrate the uniqueness, we must prove that if \(u\) satisfies the weak formulation with \(u_{\text{init}} = 0\) then \(u\) is null almost everywhere. This conclusion is based upon a duality argument, sometimes referred to as the Hölmgren method. Let \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\), such that \(\psi(t, \cdot) = 0\) for \(t \ge T\). We solve \(\partial_t \phi + a \partial_x \phi = \psi\) with the final data \(\phi|_{\sigma=T} = 0\). More precisely, by integrating along the characteristics, we obtain

```
\phi(t,x) = \int_t^T \psi(\sigma, X(\sigma; t, x)) d\sigma \in C_c^1([0, +\infty) \times \mathbb{R}).
```

We can then use this test function in the weak form, which leads to

```
\int_0^\infty \int_\mathbb{R} u(t,x) \psi(t,x) dx dt = 0.
```

With this having been satisfied for all \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\), we conclude from this that \(u(t,x) = 0\) almost everywhere. \(\square\)

# 3.2.3. Upwinding principles: upwind scheme

As we had mentioned previously, the construction of a numerical scheme for [3.13] seeks to "copy" the mass balance over the control volumes. The difficulty therefore lies in defining an appropriate approximation of the flux over the interface \(x_{j+1/2}\). The upwind flux will look for the information where it comes from, with regard to the