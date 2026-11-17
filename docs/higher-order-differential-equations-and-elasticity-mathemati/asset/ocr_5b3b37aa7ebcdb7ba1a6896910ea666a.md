The balance of forces in integral form (6.535b) can re-stated in differential form by transforming the surface integral, last on the r.h.s. of (6.535b), to a volume integral; changing to index notation (notices III.91–III.95b), the stress vector is related to the unit outer normal by (6.536a) the stress tensor, so that the last term on the r.h.s. of (6.535b) becomes (6.536b):

$$T_i = T_{ij} N_j; \int_{\partial \mathcal{L}} T_i dA = \int_{\partial \mathcal{L}} T_{ij} N_j dA = \int_{\mathcal{L}} T_{ij} dA_j = \int_{\mathcal{L}} (\partial_j T_{ij}) dV, \quad (6.536a-d)$$

where was introduced the surface element (6.536c) and applied the divergence theorem (III.9401a-d) ≡ (6.536d). Substituting (6.536d) in (6.535) leads to a volume integral (6.537b):

$$\rho \equiv \frac{dm}{dV}; \int_{\mathcal{L}} \left[ \frac{d}{dt} (\rho v_i) - f_i - \partial_j T_{ij} \right] dV = 0, \quad (6.537a, b)$$

where was introduced the mass density (6.537a) or mass per unit volume. Since (6.537b) must hold for an arbitrary volume follows (problem 277) the momentum equation (6.538) stating the balance between: (i) the inertia force equal to the time derivative of the linear momentum that equals the velocity times mass density; (ii) the force per unit volume; and (iii) the divergence of the stress tensor:

$$\frac{d}{dt} (\rho v_i) = f_i + \partial_j T_{ij}. \quad (6.538)$$

If the mass density is independent of time (6.539a), the inertia force balancing the volume forces and surface stresses is (6.539b) equal to the product of the mass density by the acceleration (6.539c):

$$\frac{d\rho}{dt} = 0; \quad f_i + \partial_j T_{ij} = \rho \frac{dv_i}{dt} = \rho a_i, \quad a_i \equiv \frac{dv_i}{dt}, \quad (6.539a-d)$$

defined (6.539d) as the derivative of the velocity with regard to time. In particular, (problem 278) in the absence of stresses (6.540a) and for mass density independent of time (6.540b) follows the Newton (1686) law stating that the force per unit volume (6.540c) balances the product of mass density by acceleration:

$$T_{ij} = 0 = \frac{d\rho}{dt}; \quad f_i = \rho a_i. \quad (6.540a-c)$$

The general case (6.538) of mass density dependent on time, also including surface stresses in addition to volume forces, is retained in the sequel, for example next when considering the balance of moments (subsection 6.8.4).