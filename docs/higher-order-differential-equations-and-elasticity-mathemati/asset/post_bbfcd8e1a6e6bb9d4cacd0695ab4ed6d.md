
The solution of the differential equation (6.626b) is a linear combination of exponentials (6.627a) that may be replaced by circular and hyperbolic cosines and sines:

```
\(\Phi_m(y) = C_+ \cosh(|\partial_+|y) + C_- \sinh(|\partial_+|y) + C^+ \cos(|\partial_-|y) + C^- \sin(|\partial_-|y).\)
(6.645)
```

The symmetry (6.631a) of the boundary conditions (6.624a–c) again suppresses (6.631b, c) the odd functions in (6.645), leading (6.625b) to the shape of the directrix:

```
\(\xi_M(x, y) = \left[C_+ \cosh(|\partial_+|y) + C^+ \cos(|\partial_-|y)\right] \sin\left(\frac{m\pi x}{a}\right),\)
(6.646)
```

instead of (6.631d). Substituting (6.646) in the boundary conditions (6.624a–c) yields the homogeneous system of equations:

```
\(\left[\begin{array}{ c c }
\left(|\partial_+|^2 - \frac{m^2\pi^2\sigma}{a^2}\right) \cosh\left(|\partial_+|\frac{b}{2}\right) & -\left(|\partial_-|^2 + \frac{m^2\pi^2\sigma}{a^2}\right) \cos\left(|\partial_-|\frac{b}{2}\right) \\
|\partial_+|\left(|\partial_+|^2 - \frac{m^2\pi^2\sigma}{a^2}\right) \sinh\left(|\partial_+|\frac{b}{2}\right) & |\partial_-|\left(|\partial_-|^2 + \frac{m^2\pi^2\sigma}{a^2}\right) \sin\left(|\partial_-|\frac{b}{2}\right)
\end{array}\right] \left[\begin{array}{ c }
C_+ \\
C^+
\end{array}\right] = 0.\)
(6.647)
```

A non-trivial solution (6.635a) requires that the determinant of the matrix in (6.647) vanish:

```
\(0 = \left(\mu_-^2 - \sigma\right)|\mu_-|\left(\mu_-^2 + 1\right) \cosh\left(|\partial_+|\frac{b}{2}\right) \sin\left(|\partial_-|\frac{b}{2}\right)\)
\(+ \left(\mu_-^2 + \sigma\right)|\mu_+|\left(\mu_+^2 - 1\right) \sinh\left(|\partial_+|\frac{b}{2}\right) \cos\left(|\partial_-|\frac{b}{2}\right);\)
(6.648)
```

also (6.634a) in the form (6.649a, b) implies (6.649c):

```
\(\mu_+^2 \equiv \left(\frac{|\partial_-|a}{m\pi}\right)^2 = \frac{k^2a}{m\pi} + 1 > 2, \quad \mu_-^2 \equiv \left(\frac{|\partial_-|a}{m\pi}\right)^2 = \frac{k^2a}{m\pi} - 1 > 0;\)
\(\mu_-^2 - 1 = \frac{k^2a}{m\pi} \mu_+^2 + 1 > 1.\)
(6.649a–c)
```

Substituting (6.649c) simplifies (6.648) to:

\(0 = (\mu^2 - \sigma)|\mu_+| \tan \left( |\vartheta_-| \frac{b}{2} \right) + (\mu^2 + \sigma)|\mu_+| \tanh \left( |\vartheta_+| \frac{b}{2} \right).\) (6.650)

The second term on the r.h.s. of (6.650) is bounded:

\(0 < (\mu^2 - \sigma)|\mu_+| \tanh \left( |\vartheta_+| \frac{b}{2} \right) \le (\mu^2 - \sigma)|\mu_+|,\) (6.651a)

whereas the first term varies (Panel 6.1) between \(-\infty\) and 0 in the intervals:

\(n = 0, 1, ... \quad \left( n + \frac{1}{2} \right) \pi < |\vartheta_-| \frac{b}{2} < (n + 1) \pi ;\) (6.651b, c)

thus there must be a root of (6.650) in each of the intervals (6.651b) and buckling is always possible. The smallest (6.652a) root lies (6.628a) in the range (6.652b):

\(n = 0: \quad \pi^2 < |\vartheta_-|^2 b^2 = \frac{m^2 \pi^2 b^2}{a^2} \left( \frac{k^2 a}{m \pi} - 1 \right) < 4 \pi^2,\) (6.652a, b)

that is equivalent (6.649b) to (6.652b) \(\equiv\) (6.652c):

\(\frac{m^2 \pi^2}{a^2} \left( 1 + \frac{a^2}{m^2 b^2} \right)^2 < k^4 = - \frac{12 (1 - \sigma^2) P}{h^2 E} < \left( 1 + \frac{4 a^2}{m^2 b^2} \right)^2 \frac{m^2 \pi^2}{a^2}.\) (6.652c)

It follows that the lowest critical buckling load lies in the range:

\(-P_b \equiv \frac{h^2 E}{12 (1 - \sigma^2)} \left( \frac{m \pi}{a} + \frac{\pi a}{m b} \right)^2 < -P < \frac{h^2 E}{12 (1 - \sigma^2)} \left( \frac{m \pi}{a} + \frac{4 \pi a}{m b} \right)^2 \equiv -P_a.\) (6.653a, b)

It has been shown that (problem 310) the linear bending of a rectangular plate (Figure 6.29b) under compression at the two supported sides leads (Table 6.8) to three cases: (I) for traction (6.643a) there is (problem 310) no buckling (6.643b); (II)/(III) for weak (6.629b) [strong (6.444a)] compression [problem 311 (312)] the lowest critical buckling load lies in the range (6.641a, b) [6.653a, b)] that involves smaller (larger) compressions (6.653c, d):

\(-P_d = -P_c \left( 1 + \frac{4 a^2}{m^2 b^2} \right) \ge -P_r, \quad -P_b = -P_a \frac{1 + \sigma}{1 - \sigma} \left( 1 + \frac{a^2}{m^2 b^2} \right) \ge -P_s,\) (6.653c, d)

and the shape of the buckled directrix is specified by (6.631d) [(6.646)] for the n-th mode. The linear bending (section 6.7) with in-plane stresses (section 6.8) is generalized next (section 6.9) to non-linear strong bending that is coupled to in-plane stresses.

## 6.9 Non-Linear Coupling in a Thick Plate (Foppl 1907, Von Karman 1910)

The linear bending of a plate (section 6.7) causes negligible in-plane stresses, and thus buckling (section 6.8) is due to externally imposed constant stresses as for a membrane (section 6.5). The weak bending (in-plane stresses) in a plate are described [section 6.7 (6.6)] by the transverse displacement (stress function). The non-linear bending corresponds to large slope of the elastica that may be associated with large displacement and non-uniform in-plane stresses, thus also involving strong bending. Thus the non-linear strong bending is described by two variables; namely, the transverse displacement and stress function, that satisfy two differential equations that must be: (i) non-linear due to the large displacements, strains, and stresses; and (ii) coupled because a large bending displacement is associated with non-uniform in-plane stresses and vice-versa. The first non-linear differential equation is the stress balance for the transverse displacement in the weak bending of a plate (section 6.8) that also applies to strong bending (section 6.9) with non-constant in-plane stresses specified by the stress function (subsection 6.9.1). A second coupled equation relating the stress function and transverse displacement is obtained (subsection 6.9.3) from the exact strain tensor. The strain tensor has contributions from (subsection 6.9.2) the transverse displacement and in-plane linear and non-linear stresses. Neglecting the latter, the elastic energy (subsection 6.9.4) has contributions from the transverse and in-plane displacements and their non-linear coupling; equating the variation of the total elastic energy to the work of transverse and in-plane forces leads to the balance equations and boundary conditions (subsection 6.9.5). Simple exact solutions of the non-linear balance equations exist, for example for an elliptic plate (subsection 6.9.6), but the boundary conditions are inaccurate at low-order (subsection 6.9.7). Solutions of the balance equations together with the boundary conditions with high-order accuracy can be obtained using perturbation expansions (subsection 6.9.8); in particular in the axisymmetric case (subsection 6.9.9) the non-linear coupling of bending and stretching (subsection 6.9.10) can be calculated exactly to all orders (subsection 6.9.11). The general method (subsection 6.9.17) is illustrated up to the lowest order of non-linearity (subsection 6.9.12) for a heavy circular plate (subsection 6.9.13) under axial compression (subsection 6.9.14) and clamped at the boundary (subsections 6.9.15–6.9.16).

### 6.9.1 Transverse Displacement with Non-Uniform In-Plane Stresses

The balance equation (6.530) specifying the transverse displacement for the weak bending of a plate under in-plane stresses also applies to the strong bending of the plate allowing for non-uniform in-plane stresses:

f = \nabla^2 (D \nabla^2 \zeta) - h T_{\alpha\beta} \partial_{\alpha\beta} \zeta - h (\partial_\beta \zeta) (\partial_\alpha T_{\alpha\beta}). \quad (6.654)

In the absence of inertia (6.655b) and in-plane (6.655a) volume forces, (6.655c) the momentum equation (6.538) states that the divergence of the stresses is zero (6.655d):

\alpha, \beta = 1, 2: \quad f_\alpha = 0 = \frac{\partial}{\partial x_\beta} (\sigma_{\alpha\beta}); \quad \partial_\alpha T_{\alpha\beta} = 0, \left\{ T_{xx}, T_{yy}, T_{xy} \right\} = \left\{ \partial_{yy} \Theta, \partial_{xx} \Theta, -\partial_{xy} \Theta \right\}, \quad (6.655a-e)

implying that in (6.654): (i) the last term on the r.h.s. is zero; and (ii) the in-plane stresses (6.655e) derive from a stress function (6.328a-c; 6.329a-d). Assuming a constant bending stiffness for an isotropic plate (6.314d) the balance equation (6.654) becomes:

\frac{f}{h} = \frac{E h^2}{12(1-\sigma^2)} \nabla^4 \zeta - (\partial_{yy} \Theta) (\partial_{xx} \zeta) - (\partial_{xx} \Theta) (\partial_{yy} \zeta) + 2 (\partial_{xy} \Theta) (\partial_{xy} \zeta). \quad (6.656)

In the balance equation (6.656): (i) the first (bending) term on the r.h.s. is linear for a transverse displacement with small slope (6.410b); and (ii) the second term on the r.h.s. is a non-linear coupling to the in-plane stresses. In order to close the system, a second relation between the transverse displacement and stress function is needed; namely, the complementary relation (6.657):

E \left[ (\partial_{xy} \zeta)^2 - (\partial_{xx} \zeta) (\partial_{yy} \zeta) \right] = \nabla^4 \Theta = \partial_{xxxx} \Theta + \partial_{xxyy} \Theta + 2 \partial_{xxyy} \Theta, \quad (6.657)

that will be obtained in the sequel (subsections 6.9.2–6.9.3). Thus the strong non-linear bending of a plate is specified (problem 313) by the biharmonic equation for the transverse displacement (6.656) (stress function (6.657)) with non-linear coupling (Foppl 1907; von Karman 1910) through cross-terms; the coefficients involve the Young modulus E and Poisson ratio \sigma for an isotropic plate of thickness h and the transverse force per unit area f appears as a forcing term. If (problem 314) the curvatures are small (6.658a) and the cross product with the stresses also, (6.658b) the transverse displacement (6.658c) (stress function (6.658d)) both satisfy decoupled biharmonic equations:

(\partial_{\alpha\beta} \zeta)^2 - 0 - T_{\alpha\beta} \partial_{\alpha\beta} \zeta; \quad \nabla^4 \zeta - f = 0 = \nabla^4 \Theta, \quad (6.658a-d)
