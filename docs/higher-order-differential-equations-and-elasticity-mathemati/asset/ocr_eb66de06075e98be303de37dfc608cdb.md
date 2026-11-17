# 6.9.1 Transverse Displacement with Non-Uniform In-Plane Stresses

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