and the conditions (3.222b–d) mean that it vanishes. The integrability conditions (3.222b–d) are necessary; they are also sufficient as follows from the Stokes theorem (3.150a, b; 3.151a, b). It has been shown that the first-order differential in three-variables (3.219) is (standard LXXIV) exact (3.220a) ≡ (3.224b) and has general integral (3.224e):

```
\bar{X} \in c^1(|R|) : 0 = \bar{X}.dx = d\Phi \Leftrightarrow \bar{\Omega} \equiv \nabla \wedge \bar{X} = 0 \Leftrightarrow \bar{X} = \nabla \Phi \Leftrightarrow \Phi(x) = C,
```

specifying a family of twice continuously differentiable (3.221e) surfaces orthogonal (3.234b) to the continuously differentiable (3.222a) = (3.224a) vector of coefficients if the latter has zero curl (3.222b–d) = (3.225a, b; 3.224c). For example (3.225a) is an exact differential:

```
0 = \alpha x^{\alpha-1} y^\beta z^\delta dx + \beta x^\alpha y^{\beta-1} z^\delta dy + \gamma x^\alpha y^\beta z^{\delta-1} dz = d(x^\alpha y^\beta z^\delta), x^\alpha y^\beta z^\delta = C,
```

with general integral (3.225b); it can be checked that the vector of coefficients has zero curl (3.222b–d).

# 3.9.2 Integrating Factor and Integrability Condition

If the integrability conditions (3.222b–d) are not met, then the differential in three variables (3.219) is inexact. A surface orthogonal to the vector of coefficients will still exist (Figure 3.7) if there is an integrating factor that multiplied by the inexact differential (3.219) renders it exact (3.226a), implying (3.226b):

```
\lambda(X dx + Y dy + Z dz) = d\Phi: \left\{ \frac{\partial \Phi}{\partial x} \frac{\partial \Phi}{\partial y} \frac{\partial \Phi}{\partial z} \right\} = \lambda(X, Y, Z).
```

There are: (i) three conditions to be satisfied, namely the three components {X, Y, Z} of the vector of coefficients (3.226b); (ii) only two free functions, namely the integral \Phi and the integrating factor \lambda. Thus one constraint or integrability condition must be imposed on the vector of coefficients so that an integrating factor exists. This condition is obtained by substituting (3.226b) in (3.222b–d), assuming that the integral has continuous second-order derivatives:

```
\frac{\partial}{\partial y} (\lambda X) = \frac{\partial}{\partial x} (\lambda Y), \frac{\partial}{\partial z} (\lambda X) = \frac{\partial}{\partial x} (\lambda Z), \frac{\partial}{\partial z} (\lambda Y) = \frac{\partial}{\partial y} (\lambda Z);
```