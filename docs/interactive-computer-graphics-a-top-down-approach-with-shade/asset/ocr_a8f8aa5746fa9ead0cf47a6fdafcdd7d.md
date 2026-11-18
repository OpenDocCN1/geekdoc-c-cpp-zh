tion onto the plane of the line between the viewer and the star. The camera can still be rotated about the direction it is pointed by a twist angle.

# 4.4 PARALLEL PROJECTIONS

A parallel projection is the limit of a perspective projection in which the center of projection is infinitely far from the objects being viewed, resulting in projectors that are parallel rather than converging at the center of projection. Equivalently, a parallel projection is what we would get if we had a telephoto lens with an infinite focal length. Rather than first deriving the equations for a perspective projection and computing their limiting behavior, we will derive the equations for parallel projections directly using the fact that we know in advance that the projectors are parallel and point in a direction of projection.

![](bbox=[0.7, 0.31, 0.93, 0.47])

# 4.4.1 Orthogonal Projections

Orthogonal or **orthographic** projections are a special case of parallel projections, in which the projectors are perpendicular to the view plane. In terms of a camera, orthogonal projections correspond to a camera with a back plane parallel to the lens, which has an infinite focal length. Figure 4.21 shows an orthogonal projection with the projection plane _z_ = 0. As points are projected into this plane, they retain their _x_ and _y_ values, and the equations of projection are

```
x_p = x,
y_p = y,
z_p = 0.
```

We can write this result using our original homogeneous coordinates:

```
\(\begin{bmatrix} x_p \\ y_p \\ z_p \\ 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix} .\)
```

To prepare ourselves for a more general orthogonal projection, we can write this expression as

```
\(\mathbf{q} = \mathbf{Mp},\)
```

where

```
\(\mathbf{p} = \begin{bmatrix} x \\ y \\ z \\ 1 \end{bmatrix} ,\)
```