![](bbox=[0.06, 0.1, 0.45, 0.28])

FIGURE 10.11 Blending polynomials for interpolation.

# ## 10.4.2 The Cubic Interpolating Patch

There is a natural extension of the interpolating curve to an interpolating patch. A bicubic surface patch can be written in the form

```
p(u, v) = \sum_{i=0}^3 \sum_{j=0}^3 u^i v^j c_{ij},
```

where c_{ij} is a three-element column matrix of the x, y, and z coefficients for the ijth term in the polynomial. If we define a 4 x 4 matrix whose elements are three-element column matrices,

```
C = [c_{ij}],
```

then we can write the surface patch as

```
p(u, v) = u^T C v,
```

where

```
v = \begin{bmatrix} 1 \\ v \\ v^2 \\ v^3 \end{bmatrix}.
```

A particular bicubic polynomial patch is defined by the 48 elements of C—that is, 16 three-element vectors.

Suppose that we have 16 three-dimensional control points p_{ij}, i = 0, ..., 3, j = 0, ..., 3. We can use these points to specify an interpolating surface patch, as shown in Figure 10.12. If we assume that these data are used for interpolation at the equally spaced values of both u and v of 0, 1/3, 2/3, and 1, then we get three sets of 16