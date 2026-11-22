![](bbox=[0.41, 0.06, 0.87, 0.39])

**FIGURE 30.2**
A grid used for the finite-difference solution of parabolic PDEs in two independent variables such as the heat-conduction equation. Note how, in contrast to Fig. 29.3, this grid is open-ended in the temporal dimension.

Substituting Fourier's law of heat conduction [Eq. (29.4)] results in

```
k \frac{\partial^2 T}{\partial x^2} = \frac{\partial T}{\partial t}
(30.1)
```

which is the heat-conduction equation.

Just as with elliptic PDEs, parabolic equations can be solved by substituting finite divided differences for the partial derivatives. However, in contrast to elliptic PDEs, we must now consider changes in time as well as in space. Whereas elliptic equations were in all relevant dimensions, parabolic PDEs are temporally open-ended (Fig. 30.2). Because of their time-variable nature, solutions to these equations involve a number of new issues, notably stability. As this, as well as other aspects of parabolic PDEs, will be examined in the following sections as we present two fundamental solution approaches—explicit and implicit schemes.

# 30.2 EXPLICIT METHODS

The heat-conduction equation requires approximations for the second derivative in space and the first derivative in time. The former is represented in the same fashion as for the Laplace equation by a centered finite-difference:

```
\frac{\partial^2 T}{\partial x^2} = \frac{T_{i+1}^l - 2T_i^l + T_{i-1}^l}{\Delta x^2}
(30.2)
```