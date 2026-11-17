Thus were obtained (problem 252) the displacement vector (6.432a; 6.433a–d; 6.435a–c), strain (6.436a–c; 6.437a–f) and stress (6.440a–f) tensors for the weak linear bending of a plate.

# 6.7.8 Balance of Elastic Energy and Work of the Normal Forces

The elastic energy per unit volume is given by (II.8.6b) ≡ (6.441a):

```
2E_d = \sum_{i,j=1}^3 T_{ij}S_{ij} = \sum_{\alpha,\beta=1}^3 T_{\alpha\beta}S_{\alpha\beta} = T_{xx}S_{xx} + T_{yy}S_{yy} + 2T_{xy}S_{xy}
= \frac{E}{1-\sigma^2} \left[ S_{xx}(S_{xx} + \sigma S_{yy}) + S_{yy}(S_{yy} + \sigma S_{xx}) \right] + \frac{2E}{1+\sigma}(S_{xy})^2
= \frac{E}{1-\sigma^2} \left[ (S_{xx})^2 + (S_{yy})^2 + 2\sigma S_{xx}S_{yy} + 2(1-\sigma)(S_{xy})^2 \right]
= \frac{E}{1-\sigma^2} \left[ (S_{xx} + S_{yy})^2 + 2(1-\sigma) \left[ (S_{yy})^2 - S_{xx}S_{yy} \right] \right\},
(6.441a–f)
```

where (6.440a–c) appear only in the in-plane stresses and strains (6.441b, c), that are related to (6.314a–c), leading to (6.441d–f). The elastic energy per unit volume of the weak linear bending of a bar is (problem 253) given by: (i) (6.441f) in terms of the in-plane strains; (ii) (6.442a) in terms (6.536a) of the curvatures and twist; and (iii) (6.442c) in terms (6.436b) of the second-order derivatives of the transverse displacement

```
2E_d = \frac{z^2 E}{1-\sigma^2} \left[ (k_x + k_y)^2 + 2(1-\sigma)(\tau^2 - k_x k_y) \right]
= \frac{z^2 E}{1-\sigma^2} \left[ (\partial_x \zeta_x + \partial_y \zeta_y)^2 + 2(1-\sigma) \left[ (\partial_y \zeta_x)^2 - (\partial_x \zeta_y)(\partial_y \zeta_x) \right] \right].
(6.442a, b)
```

Integrating over the thickness of the plate (6.412a) leads to the elastic energy per unit area (6.443a) ≡ (6.443b):

```
2E_d = 2 \int_{-h/2}^{+h/2} E_d dz = \frac{h^3 E}{12(1-\sigma^2)} \left[ (\partial_x \zeta_x + \partial_y \zeta_y)^2 + 2(1-\sigma) \left[ (\partial_x \zeta_y)^2 - (\partial_x \zeta_y)(\partial_y \zeta_x) \right] \right]
= D \left[ (\nabla^2 \zeta)^2 + 2(1-\sigma) \left[ (\partial_x \zeta_y)^2 - (\partial_x \zeta_y)(\partial_y \zeta_x) \right] \right].
(6.443a–c)
```

where was introduced (6.443c) the bending stiffness (6.413d). The expressions (6.443b) ≡ (6.427b) for the elastic energy of weak bending of a thin plate coincide