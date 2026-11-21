and a necessary and sufficient condition is that it has zero curl (4.438c) as follows from: (i) the two-dimensional form (subsection III.5.8.1) of the theorem on irrotational fields (III.5.240a-d) = (4.438a-c); and (ii) the condition (subsection 3.8.1) that \(d\Phi\) is an exact differential (3.153a-d) = (4.438a-c). A dynamical system is *conservative* if there is a conserved quantity (4.439a):

```
\(E(x, \dot{x}) = const; \quad \dot{x} = -\frac{\partial \Phi}{\partial x'}, \quad E = \frac{\dot{x}^2}{2} + \Phi(x), \quad (4.439a-c)\)
```

for example, a force depending only on position (4.439b) leads to the conservation of energy (4.439c) as follows from:

```
\(0 = \ddot{x} \left( \dot{x} + \frac{\partial \Phi}{\partial x} \right) = \ddot{x} \dot{x} + \frac{\partial \Phi}{\partial x} \dot{x} = \frac{d}{dt} \left( \frac{\dot{x}^2}{2} + \Phi \right) = \frac{dE}{dt}. \quad (4.439d)\)
```

Taking as an example the linear second-order system with constant coefficients (4.437b) = (4.440a), it follows (4.440b):

```
\(\ddot{x} = -2\lambda \dot{x} - \omega_0^2 x; \quad -4\lambda \dot{x}^2 = 2\dot{x}(\dot{x} + \omega_0^2 x) = \frac{d}{dt} \left( \dot{x}^2 + \omega_0^2 \dot{x} \right), \quad (4.440a, b)\)
```

that the system is conservative (4.441b) only if there is no damping or amplification (4.441a):

```
\(\lambda = 0: \quad const = \dot{x}^2 + \omega_0^2 x = 2E. \quad (4.441a, b)\)
```

The main motivation for the consideration of bifurcations of dynamical systems (subsections 4.8.1-4.8.3) is the non-linear cases addressed next (subsections 4.8.4-4.8.9).

# 4.8.4 Non-Linear Perturbation of a Spiral Flow

A constant angular velocity (4.442a) and linear radial velocity (4.442b) form a linear dynamical system (4.442c) corresponding (section I.12.6) to a spiral flow (4.442d):

```
\(\frac{d\theta}{dt} = \Omega = const, \quad \frac{dr}{dt} = qr: \quad \frac{dr}{d\theta} = \frac{q}{\Omega}r, \quad \Omega \log r - q\theta = const. \quad (4.442a-d)\)
```

The general non-linear perturbation of (4.443a, b) corresponding to a gradient dynamical system is:

```
\(\frac{d\theta}{dt} = \Omega + \frac{\partial \Phi}{\partial \theta}, \quad \frac{dr}{dt} = qr + \frac{\partial \Phi}{\partial r}. \quad (4.443a, b)\)
```