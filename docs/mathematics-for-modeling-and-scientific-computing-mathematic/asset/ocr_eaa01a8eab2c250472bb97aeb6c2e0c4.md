The coefficients of this matrix are indeed positive, which leads back to an argument that the maximum principle is satisfied. We remark that the evaluation of the solution at a point \(x_0\) depends on the values over all points situated to the left of \(x_0\).

+   - As noted in [BRU 97], explicit and implicit schemes result in an approximation which is consistent up to \(\partial(\Delta t^2 + \Delta x^2)\) of the equation

```
\(\partial_t u_\delta + c \partial_x u_\delta = \delta \partial_{xx}^2 u_\delta\)
```

where \(\delta\) is a function of the numerical parameters which depend on the scheme used

```
\(\delta_{\text{Exp}} = \frac{c}{2}(h - c\Delta t), \qquad \delta_{\text{Imp}} = \frac{c}{2}(h + c\Delta t).\)
```

![](bbox=[0.18, 0.35, 0.82, 0.6])

**Figure 3.16.** Simulation of the transport equation by the implicit upwind scheme and comparison with the exact solution at different times. For the color version of this figure, see www.iste.co.uk/goudon/mathmodel.zip

In the explicit case, we recover the condition \(\Delta t \le \frac{h}{2}\), without which this convection-diffusion equation is unstable (examine the behavior of the Fourier transform), but by increasing \(\Delta t\). We reduce the diffusion. In the implicit case, the diffusion term does not cancel and grows with \(\Delta t\). The implicit scheme inherently introduces a stronger numerical diffusion which further distorts the result. Figure 3.16 compares the exact solution with the numerical solution given by the implicit upwind scheme: this result is to be compared with Figure 3.13, which shows the solution from the explicit upwind scheme, in the same numerical conditions (\(h = 0.0134\), \(\Delta t = 0.0083\)). We clearly see that the implicit solution is subjected to stronger numerical diffusion. This analysis is completed by Figure 3.17, where we examine the influence of the time step on the performances of the explicit and implicit schemes, for