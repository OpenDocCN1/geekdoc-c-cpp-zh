the scalar wave field is now given through the inverse Laplace transform at least in the Schwartz Distributional sense ([2]1) (see also Appendix D).

```
U(x, t) = \mathcal{L}_{D^1(R^+)}^{-1}(\tilde{U}(x, s))
= \mathcal{L}_{D^1(R^+)}^{-1} \left\{ \int_{R^N} \left[ \bar{G}(x, y; s) \left( \frac{s}{q} f + \frac{h}{q} + C_0^2 \tilde{F}(., s) \right) (y) d^N y \right] \right\}
(10.10)
```

It is worth call attention again that since one has a Cauchy initial value problem, one in principle does not have any problem with imposing causality on the obtained wave field configurations. Opposite to previous studies on the subject ([3], [4] and appendix C). Note also that the "operational" representation Equation (10.10) is a good candidate for numerical-computer oriented calculations, after time and space suitable discretizations ([4]). (See appendix B).

For the Mathematical oriented readers, one has the rigorous Wiener path integral representation (associated to the diffusion "positive" Laplacian \(-\frac{1}{2}\Delta\)) for the solution of the wave Equation (10.6) in the frequency domain (see the ref. [1] for Mathematical notation).

The below written rigorous mathematical formulae will not be used in what follows.

```
\tilde{U}(x, s) = \int_0^\infty d\zeta \left[ \int_{C([0, \zeta], R^N)} d^{Wiener}_{(x, \zeta)} \mu[\vec{\omega}(\sigma)] \exp \left( -s^2 \int_0^\zeta \frac{d\sigma}{q(C_0 \vec{\omega}(\sigma))} \right) \right]
\times \left[ s \left( \frac{f(C_0 \vec{\omega}(\zeta))}{q(C_0 \vec{\omega}(\zeta))} \right) + \frac{h(C_0 \vec{\omega}(\zeta))}{q(C_0 \vec{\omega}(\zeta))} + C_0^2 \tilde{F}(C_0 \vec{\omega}(.), s) \right]
(10.11)
```

note that full mathematical conditions on the initial datum leading to each fixed \(x \in R^N\) to a s-function which admits non-distributional inverse Laplace transforms remains on open problem as far as we know. Certainly no problem if one choose datum such that \(\tilde{U}(0, s)\) is an analytic function \(s = \sigma + i\zeta\) in the half-plane Real \((s) > \infty\), vanishes at \((s) \to \infty\) at all half-planes Real \((s) > \alpha + \delta (\delta \in R^+)\) uniformly with respect to arg\((s) = \text{arctg}(\frac{\zeta}{\sigma})\), besides the following integrability condition ([2]).

```
\int_{-\infty}^{+\infty} |U(., \alpha + \sigma + i\zeta)| d\zeta < \infty
```