away from the repeller at the origin (infinity); (I.v) thus the spirals both inside and outside tend to the limit cycle that is stable; (L.v) the bifurcation q = 0 corresponds to a stable vortex. The case II of a Hopf supercritical bifurcation (Figure 4.25b) corresponds \(\mu > 0\) to (I.i) for q > 0 to an outward spiral away from the repeller at the origin; (II.i) for q < 0 since q < 0 to a limit cycle; (II.ii-iv) inside (outside) the limit cycle there is an inward (outward) spiral towards the attractor at the origin (infinity); (II.v) thus the spirals both inside and outside move away from the limit cycle that is unstable; (II.v) the bifurcation q = 0 corresponds to an unstable vortex. The example of the Hopf bifurcations include the non-linear resonance of a damped anharmonic oscillator (subsections 4.6.7-4.6.8) at the second harmonic of the natural frequency (Figure 4.15) and the van der Pol oscillator considered next (subsection 4.8.5).

# 4.8.6 Linear Damping with Non-Linear Dependence on the Displacement (van der Pol 1922)

An example of non-linear oscillator with non-separable displacement and velocity terms is (4.448c) the van der Pol oscillator (1922):

```
\(\gamma > 0, \quad h(x) = h(-x) \in D: \quad \ddot{x} + \gamma h(x)\dot{x} + \omega_0^2 x = 0, \quad (4.448a-c)\)
```

for which: (i) the restoring force is linear in the displacement; (ii) the friction force is linear in the velocity but the friction coefficient is a symmetric (4.448b) differentiable function of position, with magnitude of the order (4.448a). The van der Pol or mixed non-linear oscillator is equivalent to the dynamical system (4.449a, b):

```
\(\dot{x} = v, \quad \dot{v} = -\gamma h(x)v - \omega_0^2 x; \quad (4.449a, b)\)
```

using (4.449c) leads to the paths in the phase plane (4.449d):

```
\(\dot{v} \equiv \frac{dv}{dt} = \frac{dv}{dx} \frac{dx}{dt} = v \frac{dv}{dx}: \quad vdv + \omega_0^2 x dx = -\gamma h(x)v dx. \quad (4.449c, d)\)
```

Since the l.h.s. of (4.449d) is an exact differential the mixed non-linear or van der Pol oscillator (4.448a-c) has a limit cycle if the condition (4.450a) is met:

```
\(0 = \oint h(x)v dx = \oint h(x) \dot{x}^2 dt: \quad \tau = \oint dt = \oint \frac{dx}{v} = -\oint \frac{dx}{\gamma h(x)(v + \omega_0^2 x}, \quad (4.450a, b)\)
```

in this case the period is given by (4.450b), that follows from (4.449a, d).