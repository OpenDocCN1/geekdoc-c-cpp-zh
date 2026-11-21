The differential (3.357b) is invariant; that is, it takes the same form (3.360) in each allowable coordinate system (3.359a-c):

```
0 = X_{i_1 ... i_M} dx^{i_1} ... dx^{i_M}, \quad (3.360)
```

if and only if the coefficients have the transformation law:

```
X_{i_1 ... i_M} = X_{i_1 ... i_M} \frac{\partial x^{i_1}}{\partial x'^{i_1}} ... \frac{\partial x^{i_M}}{\partial x'^{i_M}}, \quad (3.361)
```

corresponding to a covariant tensor of order M that is symmetric (3.357c) in all indices. The invariance properties of differentials are addressed in the tensor calculus (notes III.91-III.9.52).

# NOTE 3.23: Factorization of Differentials of Degree Two

The consideration of differentials (notes 3.1-3.22) will be concluded with some cases of second degree in two or three variables (notes 3.23-3.24). The second-order differential in two variables (3.353) = (3.362a) can be always factorized into the product of two first-order differentials (3.363b):

```
0 = B(dy - \lambda_- dx)(dy - \lambda_+ dx), \quad 2\lambda_\pm B = -D \pm \sqrt{D^2 - 4AB}. \quad (3.362a, b)
```

This is not generally the case with (standard XCI) the second-order differential in three variables:

```
0 = A(dx)^2 + B(dy)^2 + C(dz)^2 + 2D dx dy + 2E dx dz + 2F dy dz. \quad (3.363)
```

If the condition (3.364a) is met, the second-order differential (3.363) can be substituted in the perfect square (3.364b):

```
C \neq 0: (C dz + E dx + F dy)^2
= E^2 (dx)^2 + F^2 (dy)^2 + 2EF dx dy + C[(C dz)^2 + 2(E dx + F dy) dz]
= E^2 (dx)^2 + F^2 (dy)^2 + 2EF dx dy - C[A(dx)^2 + B(dy)^2 + 2D dx dy]
= (E^2 - CA)(dx)^2 + (F^2 - BC)(dy)^2 + 2(EF - CD) dx dy;
(3.364a, b)
```

thus the differential (3.363) reduces to a difference of squares if the r.h.s. of (3.364b) is a perfect square (3.365a), implying (3.365b):

```
0 = (E^2 - CA)(F^2 - CB) - (EF - CD)^2: ABC + 2DEF - AF^2 - BE^2 - CD^2 = 0. \quad (3.365a, b)
```