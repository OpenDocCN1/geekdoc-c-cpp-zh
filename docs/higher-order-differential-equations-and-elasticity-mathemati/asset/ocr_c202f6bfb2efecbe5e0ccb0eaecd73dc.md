using (6.484b):

```
r^2 = x^2 + y^2: \frac{\partial r}{\partial x} = \frac{\partial}{\partial x} \left[ (x^2 + y^2)^{-1/2} \right] = -x(r^2 + y^2)^{-3/2} = -\frac{x}{r^2}, \quad (6.484a, b)
```

that follows from (6.484a). The curvature (6.423a) is thus given by:

```
k_x = \partial_x \zeta = \left( \cos \phi \partial_r - \frac{\sin \phi}{r} \partial_\phi \right) \left( \cos \phi \partial_r - \frac{\sin \phi}{r} \partial_\phi \right) \zeta
= \cos^2 \phi \partial_r \zeta + \frac{\sin^2 \phi}{r^2} \partial_{\phi \phi} \zeta - \frac{\sin(2\phi)}{r} \partial_{r \phi} \zeta + \frac{\sin(2\phi)}{2r^2} \partial_\phi \zeta + \frac{\sin^2 \phi}{r} \partial_r \zeta. \quad (6.485)
```

The curvature normal (6.486a) [tangent (6.486b)] to the circle corresponds to constant \(\phi = 0 (\phi = \pi/2)\) in (6.485):

```
k_r = k_x (\phi = 0) = \partial_r \zeta; \quad \partial_\phi = 0: \quad k_s = k_x \left( \phi = \frac{\pi}{2} \right) = \frac{1}{r} \partial_r \zeta, \quad (6.486a-c)
```

in agreement with (6.481a) \(\equiv\) (6.486a) and (6.481b) \(\equiv\) (6.486b, c).

It has been shown that (problem 265): (i) the curvature in polar coordinates (6.482a, b) is given by (6.485); (ii) in the particular case of a circle (6.486b) the radial (azimuthal) curvature is (6.486a) [(6.486c)], that specify the radial stress couple (6.481c, d) involving the bending stiffness (6.413c, d); (iii) the vanishing of the stress couple angles (6.460d, e) to a supported or pinned (Figure 6.23b, d) or free (Figure 6.23d) boundary, for arbitrary (Figure 6.24a), circular (Figure 6.24b) or rectangular (Figure 6.24c) shape; (iv) at a free boundary the turning moment vanishes (6.460f); (v) at a clamped boundary the slope (6.460d) vanishes; (vi) at a clamped or pinned or supported boundary the displacement vanishes (6.460a, c); (vii) at each boundary there is a pair of boundary conditions (6.460a-f) indicated in Table 6.7; (viii) the transformation of boundary conditions from a plate with arbitrary shape to circular (6.469a-f) [rectangular (6.470a-f)] shape is indicated in Table 6.6. The three types of boundary conditions are applied to circular plates: (i) clamped or pinned (subsection 6.7.16) with a concentrated force at the center (subsection 6.7.15); (ii) clamped or pinned under a uniform load (subsection 6.7.16) such as its own weight (subsection 6.7.18); and (iii) held by the center and bent by its own weight with a free boundary (subsection 6.7.19).

# 6.7.15 Bending Due to a Concentrated Force at the Center

The weak linear bending of a plate with constant (6.431a) \(\equiv\) (6.487a) bending stiffness (6.413c, d) by a concentrated force F is specified (6.431b) by (6.487b):

```
D = const: \quad D\nabla^4 \zeta = f = F\delta(x)\delta(y) = \frac{F}{2\pi r}\delta(r), \quad (6.487a-d)
```