equations from: (a) the most general non-linear with parameters depending on position and time for inhomogeneous unsteady media; (B) the classical that are linear and in some cases allow limited dependence of the parameters on position or time or both. The wave equations are put next (note 6.10) in two general forms for more detailed subsequent analysis (notes 6.11–6.23).

# NOTE 6.10: Damping and Translational and Rotary Springs

In the linear (6.780a) [(6.785a)] general one-(two-)dimensional bending wave equation for a beam (6.780b) stressed plate (6.785b]), in the external transverse applied force per unit length (6.797a) [(6.798a)] may be separated: (i) force of resistance $f_1$ depending on the velocity causing dissipation; (ii–iii) restoring forces $f_2$ [$f_3$] depending on the displacement (slope) due to a translational (rotary) spring; and (iv) the remaining external applied forces $f_c$:

```
$f_a(x,t) - f_c(x,t) = f_1(\zeta) + f_2(\zeta) + f_3(\zeta') = -\mu\zeta - v\zeta - \vartheta\zeta', \quad (6.797a, b)$
```

```
$f_a(x,y,t) - f_c(x,y,t) = f_1(\zeta) + f_2(\zeta) + f_3(\nabla\zeta) = -\mu\zeta - v\zeta - \vartheta\nabla\zeta. \quad (6.798a, b)$
```

Assuming that the three forces $f_{1,2,3}$ are (6.797b) [(6.798b)] linear: (i) the force of resistance is proportional and opposite to the velocity through the **friction coefficient** $\mu$; (ii) the restoring force due to a linear translational spring is proportional to the displacement through the **resilience** $v$; and (iii) the restoring force due to the rotary spring is proportional to the slope $\zeta' (\nabla\zeta)$ through the rotary resilience scalar $\vartheta$ (vector $\vartheta$).

Substituting (6.797b) [(6.798b)] in (6.780b) [(6.785b)] leads to the **linear general bending wave equation** _in_ one (6.799) [two (6.800)] _dimensions_:

```
\(\left(\rho_1 \ddot{\zeta}\right)^{\cdot\cdot} - (T\zeta')' + (B\zeta'')'' + \mu\zeta + v\zeta + \vartheta\zeta' = f_c(x,t), \quad (6.799)\)
```

```
\(\left(\rho_2 \ddot{\zeta}\right)^{\cdot\cdot} - \partial_\alpha(T_{\alpha\beta}\partial_\beta\zeta) + \nabla^2(D\nabla^2\zeta) + \mu\zeta + v\zeta + \vartheta\nabla\zeta = f_c(x,y,t), \quad (6.800)\)
```

consisting [problem 346 (347)] of the following seven terms from left to right: (i) the inertia force (6.754a) involving the velocity (6.73b) and the mass density per unit length (6.753c) [area (6.761b)]; (ii) the tangential stress (in-plane stresses) leading to the classical one-dimensional (two-dimensional) anisotropic wave equation; (iii) the bending stiffness for a beam (plate D); (iv) the linear resistance with friction coefficient $\mu$; (v) the linear restoring force due to a translational spring with resilience $v$; (vi) the linear restoring force due to a rotational