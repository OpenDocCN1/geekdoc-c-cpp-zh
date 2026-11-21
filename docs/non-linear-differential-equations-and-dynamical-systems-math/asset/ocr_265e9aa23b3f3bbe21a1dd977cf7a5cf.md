In the case of a force depending only on position it: (i) specifies the acceleration (4.429a); and (ii) derives from a potential (4.429b) specified to within an added constant (4.429c):

```
\dot{x} = f(x;q) = -\frac{\partial \Phi(x;q)}{\partial x}, \quad \Phi(x;q) = \int^x f(\xi;q) d\xi + C. \quad (4.429a-c)
```

The equilibrium position(s) correspond to zero force (4.430a) [stationary potential (4.430b)] and are *stable* (*unstable*) if: (i) the force has negative (positive) gradient (4.430c) [(4.430d)]; and (ii) the potential is minimum (maximum (4.430f]):

```
0 = f(\bar{x};q) = -\frac{\partial \Phi(\bar{x};q)}{\partial \bar{x}}; \quad \left\{ \begin{array}{ll} stable: & -\frac{\partial f}{\partial x} = \frac{\partial^2 \Phi}{\partial x^2} > 0, \\ unstable: & -\frac{\partial f}{\partial x} = \frac{\partial^2 \Phi}{\partial x^2} < 0. \end{array} \right. \quad (4.430a-d)
```

Next to be considered is the dependence of the equilibrium positions \(\bar{x}\) on the parameter(s) \(q\) that leads to bifurcations and stability boundaries (subsection 4.8.2).

# 4.8.2 Equilibria, Bifurcations, and Stability Boundaries (Poincaré 1881)

The equilibrium position (4.430a) \(\equiv\) (4.431a) leads to (4.431b) by differentiation with regard to the parameter:

```
0 = f(\bar{x};q): \quad 0 = \frac{df}{dq} = \frac{\partial f}{\partial q} + \frac{\partial f}{\partial x} \frac{dx}{dq}, \quad (4.431a, b)
```

where the equilibrium position depends on the parameter (Figure 4.22). If the force is stationary (4.432a); that is, the potential has an inflection point (4.432b):

```
0 = \frac{\partial f}{\partial x} = -\frac{\partial^2 \Phi}{\partial x^2}. \quad \frac{\partial f}{\partial q} \left\{ \begin{array}{ll} = 0 & singular bifurcation, \\ \neq 0 & vertical bifurcation, \end{array} \right. \quad (4.432a-d)
```

two cases arise: (i) in the case (4.432c) \(d\bar{x}/dq\) is indeterminate, corresponding to a singular point, where no curve or several integral curves may pass, for example at the point A; (ii) in the sub-case (4.432d) then \(d\bar{x}/dq = \infty\), or \(dq/d\bar{x} = 0\), implying that there is a double root, such as the transition from two distinct real roots to a complex conjugate pair, for example at the point B. In both cases there is a change in the number of roots, and hence a change in the qualitative behavior and both points correspond to a bifurcation, namely