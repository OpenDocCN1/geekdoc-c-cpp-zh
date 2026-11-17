
## 6.8 Elastic Stability of a Stressed Orthotropic Plate

The buckling of a beam (plate) arises [sections 6.1–6.3 (6.7)] from the superposition at linear or non-linear level of: (i) the transverse deflection of a plate (section 6.7) [bar (chapter III.4)]; and (ii) in-plane stresses (section 6.5) [axial tension (section 6.4)]. The combination (i)–ii specifies (subsections 6.8.1–6.8.2) the linear transverse deflection of a plate made of an isotropic material (section 6.7) under (ii) in-plane anisotropic stresses (sections 6.5). This may be extended (i) to a plate made of an anisotropic material, such as an orthotropic plate whose stiffness depends on direction. The consideration of anisotropic materials starts with the momentum equation balancing the inertia, volume, and surface forces (subsection 6.8.3) and their moments (subsection 6.8.4) leading to the work of deformation of the stresses upon the strains (subsection 6.8.5). This specifies the thermodynamic internal energy (subsection 5.5.8) and thus the constitutive relation between the strains and residual, elastic and inelastic stresses (subsection 6.8.6). The strains are related to the elastic stresses through a stiffness matrix (subsection 6.8.7) with: (i) a maximum of 21 distinct elastic moduli for an anisotropic material without symmetries; (ii) a minimum of 2 elastic moduli, namely the Young modulus and Poisson ratio, for an isotropic material (subsection 6.8.8) for which all directions are equivalent; and (iii) an intermediate case of an orthotropic material that has 3 orthogonal planes of symmetry, leading to 9 distinct elastic moduli (subsection 6.8.9). The constitutive relation between stresses and strains is specified by the stiffness and compliance matrices (subsection 6.8.10), for example for an orthotropic material (subsection 6.8.11); this leads to the elastic energy of deformation of an orthotropic plate (subsection 6.8.12) that in the pseudo-isotropic case (subsection 6.8.13) is similar to that of an isotropic plate with different bending stiffness; this implies similar equations for the bending (buckling) of unstressed (stressed) plates (subsection 6.8.14) and related boundary conditions (subsection 6.8.15). The elastic stability or buckling of isotropic plates is considered for a rectangular shape with biaxial (uniaxial) loads [subsection 6.8.17 (6.8.18–6.8.20)]. As for a beam, the most common boundary conditions are clamped, pinned, and free (subsection 6.8.18) and buckling can be considered also for mixed boundary conditions (subsections 6.8.18–6.8.20).

### 6.8.1 Linear Buckling of a Plate under Tension

In the case of (i) bending of a plate (ii) subject to in-plane stresses there are two contributions to the transverse force per unit area: (i) the linear bending of thin plate (6.454a–c) makes the first contribution (6.528a) to the transverse force per unit area:

```
$f_1 = \nabla^2 (D \nabla^2 \zeta); \qquad \frac{f_z}{h} = -\partial_\alpha (T_{\alpha\beta} \partial_\beta \zeta). \quad (6.528a, b)$
```

(ii) the second contribution (6.528b) due to the in-plane stresses that are generally non-uniform is similar to an elastic membrane (6.369a). In (6.528a) appears the force per unit area (6.528a):

```
$f_1 = \frac{dF_1}{dS}, \qquad \frac{dF_2}{dV} = \frac{dF_2}{hdS} = \frac{f_2}{h}, \qquad (6.528c, d)$
```

and in (6.528b) the force per unit volume (6.528d) equals the force per unit area divided by the thickness. The total transverse force per unit area (6.529a) leads (6.528a, b) to (6.529b):

```
$f = f_1 + f_2: \qquad f = \nabla^2 \left( D \nabla^2 \zeta \right) - h \partial_\alpha (T_{\alpha\beta} \partial_\beta \zeta), \qquad (6.529a, b)$
```

that is, (problem 273) **the balance equation** satisfied by the transverse displacement in the strong **linear bending of a plate of stiffness** D subject to in-plane stresses $T_{\alpha\beta}$ across its thickness. For example, in Cartesian coordinates:

```
$f(x, y) = (\partial_{xx} + \partial_{yy}) \left[ D (\partial_{xx} \zeta + \partial_y \partial_y \zeta) \right] - h [\partial_x (T_{xx} \partial_x \zeta) + \partial_y (T_{yy} \partial_y \zeta) + \partial_x (T_{xy} \partial_y \zeta) + \partial_y (T_{yx} \partial_x \zeta)], \qquad (6.530)$
```

where: (i) the thickness h of the plate multiplies the in-plane stresses, because f is the transverse force per unit area; (ii) appears the bending stiffness (6.413d) involving the Young modulus E and Poisson ratio $\sigma$. The one-dimensional (problem 274) case (6.531a-c) with zero Poisson ratio (6.511f) corresponds to the bending of a beam (6.531h) $\equiv$ (6.15d) with I as the moment of inertia of the cross-section (6.9) $\equiv$ (6.412a) in the bending stiffness (6.413c, d) = (6.9a) = (6.531g):

```
$\partial_y \zeta = 0, \quad \zeta' \equiv \frac{d\zeta}{dx}, \quad T_{xx} = \frac{T}{h}, \quad T_{yy} = 0 = T_{xy}, \quad \sigma = 0, \quad D = \frac{h^3 E}{12} = EI = B: \quad f = (B \zeta'')'' - (T \zeta')'. \qquad (6.531a-h)$
```

The linear equation (6.529b) [(6.531a-h)] applies to a plate (beam) with the restriction that the slope is small $\zeta'^2 << 1 [(\nabla \zeta)^2 << 1]$. The axial T/h (in-plane $T_{\alpha\beta}$ stresses may be non-uniform, and if (a) applied at the boundary and much larger than internal stresses, can be taken as constant; and (iii) the plate (beam) need not be uniform, that is, the bending stiffness may vary with position, for example, if the material is inhomogeneous and the cross-section variable. In the case (problem 275) of uniform tension (6.532b) [in-plane stresses (6.533b)] and homogeneous material (6.532a) [(6.533a)], the transverse displacement in the linear bending of a uniform beam (plate) is (6.531f) = (6.532a) [(6.530)] \equiv (6.533c):

```
B, T = const: \quad EI\zeta''' - T\zeta'' = f = \frac{dF}{dS'}, \quad (6.532a-d)
D, T_{\alpha\beta} = const: \quad D\nabla^4\zeta - hT_{\alpha\beta}\partial_{\alpha\beta}\zeta = f = \frac{dF}{dS'}, \quad (6.533a-d)
```

and the forcing (6.532d) [(6.533d)] is by the transverse unit per length (area). The restriction of small slope for linear bending is lifted in connection with strong bending (section 6.9).

### 6.8.2 Membranes and Weak/Strong Bending of Plates

The order of magnitude of the two terms on the r.h.s. of (6.529b) is: (i) for the transverse force per unit area (6.528d) due to in-plane anisotropic stresses (6.534b), the strain tensor (6.364a) \equiv (6.534a) leads to (6.534a) where L is the linear dimension of the plate, implying (6.534b) for the in-plane stresses and hence (6.534c):

```
S_{\alpha\beta} = \frac{1}{2} (\partial_\alpha \zeta) (\partial_\beta \zeta) - (\frac{\zeta}{L})^2 : \quad T_{\alpha\beta} - E S_{\alpha\beta} - \frac{E h^2 \zeta^2}{L^2}, -f_2 = h T_{\alpha\beta} \partial_{\alpha\beta} \zeta - \frac{h E \zeta^3}{L^4}; \quad (6.534a-c)
```

(ii) for the transverse force per unit area (6.528c) due to the bending, the bending stiffness (6.413d) \equiv (6.534d) appears in (6.534e):

```
D \equiv \frac{E h^3}{12(1-\sigma^2)} \approx E h^3, \quad f_1 \equiv D \nabla^4 \zeta \approx \frac{E h^3 \zeta}{L^4}, \quad \frac{f_1}{f_2} \approx (\frac{h}{\zeta})^2, \quad (6.534d-f)
```

(iii) the ratio of the two terms on the r.h.s. of (6.529b) scales (6.534f) on the square of the ratio of the thickness of the plate h to the deflection \zeta of the directrix. Thus, (problem 276) two extreme cases and one intermediate case arise: (i/ii) the linear deflection of a membrane (6.535a) [weak linear bending of a plate (6.535c)] for which the transverse deflection is large (small) compared with the thickness, the transverse force per unit area is specified by the anisotropic Laplace (6.535b) [biharmonic (6.535d)] operator:

```
\zeta^2 >> h^2: \quad f_2 = -h \partial_\alpha (T_{\alpha\beta} \partial_\beta \zeta); \quad h^2 >> \zeta^2: \quad f_1 = \nabla^2 (D \nabla^4 \zeta); \quad (6.535a-d)
```

(iii) the coefficient in the in-plane stresses (bending stiffness) may be non-uniform; and (iv) the transverse force per unit area appears with minus (plus) sign in (6.535b) [(6.535d)] because the derivation of the balance equation for the transverse displacement of a membrane by the principle of virtual work [subsection 6.6.2 (6.7.9)]
