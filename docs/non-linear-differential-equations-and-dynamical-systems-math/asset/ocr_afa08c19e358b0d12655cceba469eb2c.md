In the case of weak damping (4.451a), the simplest symmetric damping coefficient is (4.451b):

```
\(\gamma << 1: h(x) = a - bx^2; \{x(t), v(t)\} = R\{\sin(\omega_0 t), \omega_0 \cos(\omega_0 t)\}, \quad (4.451a-d)\)
```

if the trajectory is approximately circular (4.451c, d) the condition (4.450a) of existence of a limit cycle:

```
\(\theta \equiv \omega_0 t: \quad 0 = \int_0^{2\pi} h(R \sin \theta) \dot{x}^2 d\theta = \int_0^{2\pi} (a - b R^2 \sin^2 \theta) (\omega_0 R \cos \theta)^2 d\theta\)
\(= R^2 \omega_0^2 \int_0^{2\pi} \left[a \cos^2 \theta - \frac{b}{4} R^2 \sin^2 (2\theta)\right] d\theta = R^2 \omega_0^2 \pi \left(a - \frac{b R^2}{4}\right), \quad (4.452a, b)\)
```

specifies (4.452a, b) the radius (4.453a):

```
\(R = 2 \sqrt{\frac{a}{b}}; \quad \gamma << 1: \tau = \oint \frac{dv}{\omega_0^2 x} = \int_0^{2\pi} \frac{d(\omega_0 R \cos \theta)}{\omega_0^2 R \sin \theta} = \frac{2\pi}{\omega_0}, \quad (4.453a-c)\)
```

substituting (4.451c, d) in (4.450b) specifies the period (4.453c) in the absence of damping (4.453b). Thus the mixed non-linear oscillator (4.448c), with (problem 140) weak (4.451a) damping coefficient (4.451b) with a > 0 has a stable focus at the origin and a limit cycle of radius (4.453a) and undamped (4.453b) period (4.453c) corresponding to a sub-critical Hopf bifurcation (Figure 4.25a).

# 4.8.7 Relaxation Oscillations with Mixed Damping

In the case of strong damping (4.454a) the re-scaling (4.454b) leads from a dynamical system (4.449a, b) with large coefficients:

```
\(\gamma >> 1, \ z = \frac{x}{\gamma}; \quad \dot{z} = \frac{v}{\gamma}, \quad \dot{v} = -\gamma \left[h(\gamma z)v + \omega_0^2 z\right], \quad (4.454a-d)\)
```

to a dynamical system with one small (4.454c) and one large (4.454d) coefficient. Eliminating time in the trajectory (4.454c, d) leads to the path in the phase plane (4.455a):

```
\(-[h(\gamma z)v + \omega_0^2 z] \frac{dz}{dv} = \frac{dz}{\gamma dt} = \frac{\dot{z}}{\gamma} = \frac{v}{\gamma^2}, \quad \frac{dz}{dv} = 0 \quad \text{or} \quad \omega_0^2 \frac{x}{\gamma} = -h(x)x, \quad (4.455a-c)\)
```