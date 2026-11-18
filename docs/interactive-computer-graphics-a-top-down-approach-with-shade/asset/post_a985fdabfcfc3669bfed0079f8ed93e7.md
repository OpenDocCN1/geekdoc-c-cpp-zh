
![](img/35e619ad054ed9864569136343c33f02_264_0.png)

FIGURE 4.38 Simple perspective projection.

$x = \pm z,$

$y = \pm z,$

shown in Figure 4.38. We can make the volume finite by specifying the near plane to be \(z = -near\) and the far plane to be \(z = -far\), where both \(near\) and \(far\), the distances from the center of projection to the near and far planes, satisfy

\(0 < near < far.\)

Consider the matrix

\(\mathbf{N} = \left[ \begin{array} { c c c c } { 1 } & { 0 } & { 0 } & { 0 } \\ { 0 } & { 1 } & { 0 } & { 0 } \\ { 0 } & { 0 } & { \alpha } & { \beta } \\ { 0 } & { 0 } & { -1 } & { 0 } \\ \end{array} \right] ,\)

which is similar to \(\mathbf{M}\) but is nonsingular. For now, we leave \(\alpha\) and \(\beta\) unspecified (but nonzero). If we apply \(\mathbf{N}\) to the homogeneous-coordinate point \(\mathbf{p} = [x \ y \ z \ 1]^t\), we obtain the new point \(\mathbf{q} = [x' \ y' \ z' \ w']^t\), where

```
x' = x,
y' = y,
z' = \alpha z + \beta,
w' = -z.
```

After dividing by \(w'\), we have the three-dimensional point

```
x'' = -\frac{x}{z},

y'' = -\frac{y}{z},

z'' = -\left(\alpha + \frac{\beta}{z}\right).
```

If we apply an orthographic projection along the z-axis to N, we obtain the matrix

```
\mathbf{M}_{\text{orth}}\mathbf{N} = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & -1 & 0 \end{bmatrix},
```

which is a simple perspective-projection matrix, and the projection of the arbitrary point p is

```
\mathbf{p}' = \mathbf{M}_{\text{orth}}\mathbf{N}\mathbf{p} = \begin{bmatrix} x \\ y \\ 0 \\ -z \end{bmatrix}.
```

After we do the perspective division, we obtain the desired values for $x_p$ and $y_p$:

```
x_p = -\frac{x}{z},

y_p = -\frac{y}{z}.
```

We have shown that we can apply a transformation N to points, and after an orthographic projection, we obtain the same result as we would have for a perspective projection. This process is similar to how we converted oblique projections to orthogonal projections by first shearing the objects.

The matrix N is nonsingular and transforms the original viewing volume into a new volume. We choose $\alpha$ and $\beta$ such that the new volume is the canonical clipping volume. Consider the sides

```
x = \pm z.
```

They are transformed by $x'' = -x/z$ to the planes

```
x'' = \pm 1.
```

Likewise, the sides $y = \pm z$ are transformed to

```
y'' = \pm 1.
```

![](img/35e619ad054ed9864569136343c33f02_266_0.png)

FIGURE 4.39 Perspective normalization of view volume.

The front clipping plane \( z = -near \) is transformed to the plane

```
\( z'' = - \left( \alpha - \frac{\beta}{near} \right) \).
```

Finally, the far plane \( z = -far \) is transformed to the plane

```
\( z'' = - \left( \alpha - \frac{\beta}{far} \right) \).
```

If we select

```
\(\alpha = - \frac{near + far}{near - far},\)
\(\beta = - \frac{2 * near * far}{near - far},\)
```

then the plane \( z = -near \) is mapped to the plane \( z'' = -1 \), the plane \( z = -far \) is mapped to the plane \( z'' = 1 \), and we have our canonical clipping volume. Figure 4.39 shows this transformation and the distortion to a cube within the volume. Thus, \(\mathbf{N}\) has transformed the viewing frustum to a right parallelepiped, and an orthographic projection in the transformed volume yields the same image as does the perspective projection. The matrix \(\mathbf{N}\) is called the **perspective-normalization matrix**. The mapping

```
\( z'' = - \left( \alpha + \frac{\beta}{z} \right)\)
```

is nonlinear but preserves the ordering of depths. Thus, if \( z_1 \) and \( z_2 \) are the depths of two points within the original viewing volume and

```
\( z_1 > z_2 \).
```

![](img/35e619ad054ed9864569136343c33f02_267_0.png)

then their transformations satisfy
\(z''_1 > z''_2\).

Consequently, hidden-surface removal works in the normalized volume, although the nonlinearity of the transformation can cause numerical problems because the depth buffer has a limited depth resolution. Note that although the original projection plane we placed at \(z = -1\) has been transformed by \(\mathbf{N}\) to the plane \(z' = \beta - \alpha\), there is little consequence to this result because we follow \(\mathbf{N}\) by an orthographic projection.

Although we have shown that both perspective and parallel transformations can be converted to orthogonal transformations, the effects of this conversion are greatest in implementation. As long as we can put a carefully chosen projection matrix in the pipeline before the vertices are defined, we need only one viewing pipeline for all possible views. In Chapter 6, where we discuss implementation in detail, we will see how converting all viewing volumes to right parallelepipeds by our normalization process simplifies both clipping and hidden-surface removal.

### 4.7.2 OpenGL Perspective Transformations

The function Frustum does not restrict the view volume to a symmetric (or right) frustum. The parameters are as shown in Figure 4.40. We can form the perspective matrix by first converting this frustum to the symmetric frustum with 45-degree sides (see Figure 4.39). The process is similar to the conversion of an oblique parallel view to an orthogonal view. First, we do a shear to convert the asymmetric frustum to a symmetric frustum. Figure 4.40 shows the desired transformation. The shear angle is determined by our desire to skew (shear) the point \(((left + right)/2, (top + bottom)/2, -near)\) to \((0, 0, -near)\). The required shear matrix is

```
\(\mathbf{H}(\theta, \phi) = \mathbf{H} \left( \cot^{-1} \left( \frac{left + right}{-2near} \right), \cot^{-1} \left( \frac{top + bottom}{-2near} \right) \right).\)
```

The resulting frustum is described by the planes

```
x = \pm \frac{right - left}{-2 * near},
y = \pm \frac{top - bottom}{-2 * near},
z = -near,
z = -far.
```

The next step is to scale the sides of this frustum to

```
x = \pm z,
y = \pm z,
```

without changing either the near plane or the far plane. The required scaling matrix is S(-2 * near / (right - left), -2 * near / (top - bottom), 1). Note that this transformation is determined uniquely without reference to the location of the far plane z = -far because in three dimensions, an affine transformation is determined by the results of the transformation on four points. In this case, these points are the four vertices where the sides of the frustum intersect the near plane.

To get the far plane to the plane z = -1 and the near plane to z = 1 after applying a projection normalization, we use the projection-normalization matrix N:

```
N = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & \alpha & \beta \\ 0 & 0 & -1 & 0 \end{bmatrix},
```

with \(\alpha\) and \(\beta\) as in Section 4.7.1. The resulting projection matrix is in terms of the near and far distances,

```
P = NSH = \begin{bmatrix} \frac{2*near}{right-left} & 0 & \frac{right+left}{right-left} & 0 \\ 0 & \frac{2*near}{top-bottom} & \frac{top+bottom}{top-bottom} & 0 \\ 0 & 0 & -\frac{far+near}{far-near} & -\frac{2*far*near}{far-near} \\ 0 & 0 & -1 & 0 \end{bmatrix}.
```

We obtain the projection matrix corresponding to Perspective(fovy, aspect, near, far) by using symmetry in P so

```
left = -right,
bottom = -top,
```

and simple trigonometry to determine

```
top = near * tan(fovy),
right = top * aspect,
```

simplifying P to
P = NSH = \(\begin{bmatrix} \frac{near}{right} & 0 & 0 & 0 \\ 0 & \frac{near}{top} & 0 & 0 \\ 0 & 0 & \frac{-far-near}{far-near} & \frac{-2far*near}{far-near} \\ 0 & 0 & -1 & 0 \end{bmatrix}\) .

### 4.7.3 Perspective Example

We have to make almost no changes to our previous example to go from an orthogonal projection to a perspective projection. We can substitute Frustum for Ortho and the parameters are the same. However, for a perspective view we should have

far > near > 0.

Note that if we want to see the foreshortening we associate with perspective views, we can either move the cube off the z-axis or add additional cubes to the right or left.

We can add the perspective division to our vertex shader, so it becomes

```
in vec4 vPosition;
in vec4 vColor;
out vec4 color;
uniform mat4 model_view;
uniform mat4 projection;
void main()
{
    gl_Position = projection*model_view*vPosition/vPosition.w;
    color = vColor;
}
```

The full program is in Appendix A.

## 4.8 HIDDEN-SURFACE REMOVAL

Before introducing a few additional examples and extensions of viewing, we need to deepen our understanding of the hidden-surface-removal process. Let's start with the cube we have been using in our examples. When we look at a cube that has opaque sides, depending on its orientation, we see only one, two, or three front-facing sides. From the perspective of our basic viewing model, we can say that we see only these faces because they block the projectors from reaching any other surfaces.
