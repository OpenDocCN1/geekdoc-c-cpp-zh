that may be substituted together with (6.418a) to express the elastic energy (6.425c) ≡ (6.427a) in terms of the curvatures and twist (6.427b):

```
2\bar{E}_d = D[(k_1 + k_2)^2 - 2(1-\sigma)k_1k_2] = D[(k_x + k_y)^2 - 2(1-\sigma)(k_x k_y - \tau^2)];
(6.427a, b)
```

thus derivatives of the elastic energy with regard to the curvature (6.428a, b) [twist (6.428c)] equal minus the stress (6.422a, b) [twist (6.422c)] couples:

```
\begin{Bmatrix} \frac{\partial \bar{E}_d}{\partial k_x}, & \frac{\partial \bar{E}_d}{\partial k_y}, & \frac{\partial \bar{E}_d}{\partial \tau} \end{Bmatrix} = D \{ k_x + k_y \sigma, k_y + k_x \sigma, 2(1-\sigma)\tau \} = -\{M_x, M_y, 2M_{xy}\}.
(6.428a-c)
```

It has been shown that the elastic energy (problem 250) of weak linear bending of a plate (6.425a) is specified: (i) by (6.425b) [(6.425c)] in terms of bending moments (principal curvatures); and (ii) by (6.427b) [(6.428a-c)] in terms of the curvatures and twist (stress and twist couples).

# 6.7.6 Balance of Turning Moments and Transverse Forces

The stress couples \begin{Bmatrix} M_x, M_{xy} \end{Bmatrix} \begin{bmatrix} (M_y, M_{xy}) \end{bmatrix} on the face of Figure 6.21b orthogonal to the x-(y)-axis are (6.422a-c - 6.423a-c) balanced by the turning moments:

```
N_x = -\partial_z M_x - \partial_y M_{xy} = D[\partial_z k_x + \sigma \partial_z k_y + (1-\sigma)\partial_y \tau] = D(\partial_{xx} \zeta + \sigma \partial_{yy} \zeta + (1-\sigma)\partial_{xy} \zeta) = D(\partial_{xx} \zeta + \partial_{yy} \zeta) = D \partial_z (\nabla^2 \zeta),
(6.429)
```

and likewise in the y-direction (6.430a, b):

```
\begin{Bmatrix} N_x, N_y \end{Bmatrix} = D\{\partial_z, \partial_y\} \{ \nabla^2 \zeta \} ; f = \partial_z N_x + \partial_y N_y ,
(6.430a-c)
```

the balance with the transverse force per unit area (6.430c) leads to (6.431b-d):

```
D = const: f(x,y) = D\{\partial_{xx} + \partial_{yy}\} \nabla^2 \zeta = D\nabla^4 \zeta = D(\partial_{xx} + \partial_{yy})^2 \zeta,
(6.431a-d)
```

with the bending stiffness (6.413c, d) assumed to be constant in (6.429, 6.430a, b; 6.431b-d). It has been shown that the transverse displacement of a plate under weak linear bending (6.410a-d) satisfies (problem 251) a biharmonic equation (6.431b-d) forced by the transverse force per unit area divided by the constant (6.431a) bending stiffness (6.413c, d), where h is the thickness of the plate, and (E, \sigma) the Young modulus and Poisson ratio of the material. The deflection specifies