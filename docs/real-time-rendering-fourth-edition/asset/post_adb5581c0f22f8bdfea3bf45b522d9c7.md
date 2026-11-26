
![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_117_0.png)

Figure 4.18. Transforming an axis-aligned box on the canonical view volume. The box on the left is first translated, making its center coincide with the origin. Then it is scaled to get the size of the canonical view volume, shown at the right.

The origin. The minimum corner of the AABB is (l, b, n) and the maximum corner is (r, t, f). It is important to realize that n > f, because we are looking down the negative z-axis at this volume of space. Our common sense says that the near value should be a lower number than the far, so one may let the user supply them as such, and then internally negate them.

In OpenGL the axis-aligned cube has a minimum corner of (-1, -1, -1) and a maximum corner of (1, 1, 1); in DirectX the bounds are (-1, -1, 0) to (1, 1, 1). This cube is called the canonical view volume and the coordinates in this volume are called normalized device coordinates. The transformation procedure is shown in Figure 4.18. The reason for transforming into the canonical view volume is that clipping is more efficiently performed there.

After the transformation into the canonical view volume, vertices of the geometry to be rendered are clipped against this cube. The geometry not outside the cube is finally rendered by mapping the remaining unit square to the screen. This orthographic transform is shown here:

```
P_o = S(s)T(t) = \begin{pmatrix} \frac{2}{r-l} & 0 & 0 & 0 \\ 0 & \frac{2}{t-b} & 0 & 0 \\ 0 & 0 & \frac{2}{f-n} & 0 \\ 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 & 0 & -\frac{l+r}{2} \\ 0 & 1 & 0 & -\frac{t+b}{2} \\ 0 & 0 & 1 & -\frac{f+n}{2} \\ 0 & 0 & 0 & 1 \end{pmatrix}
= \begin{pmatrix} \frac{2}{r-l} & 0 & 0 & \frac{r+l}{r-l} \\ 0 & \frac{2}{t-b} & 0 & \frac{t+b}{t-b} \\ 0 & 0 & \frac{2}{f-n} & \frac{f+n}{f-n} \\ 0 & 0 & 0 & 1 \end{pmatrix} . \quad (4.63)
```

As suggested by this equation, \(\mathbf{P}_o\) can be written as the concatenation of a translation, \(\mathbf{T}(\mathbf{t})\), followed by a scaling matrix, \(\mathbf{S}(\mathbf{s})\), where \(\mathbf{s} = (2/(r-l), 2/(t-b), 2/(f-n))\), and \(\mathbf{t} = (-(r+l)/2, -(t+b)/2, -(f+n)/2)\). This matrix is invertible, i.e., \(\mathbf{P}_o^{-1} = \mathbf{T}(-\mathbf{t})\mathbf{S}((r-l)/2, (t-b)/2, (f-n)/2)\).

In computer graphics, a left-handed coordinate system is most often used after projection—i.e., for the viewport, the x-axis goes to the right, y-axis goes up, and the z-axis goes into the viewport. Because the far value is less than the near value for the way we defined our AABB, the orthographic transform will always include a mirroring transform. To see this, say the original AABB is the same size as the goal, the canonical view volume. Then the AABB’s coordinates are \((-1, -1, 1)\) for \((l, b, n)\) and \((1, 1, -1)\) for \((r, t, f)\). Applying that to Equation 4.63 gives us

```
\(\mathbf{P}_o = \left( \begin{array}{cccc} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & -1 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right),\) (4.64)
```

which is a mirroring matrix. It is this mirroring that converts from the right-handed viewing coordinate system (looking down the negative z-axis) to left-handed normalized device coordinates.

DirectX maps the z-depths to the range [0, 1] instead of OpenGL’s [-1, 1]. This can be accomplished by applying a simple scaling and translation matrix applied after the orthographic matrix, that is,

```
\(\mathbf{M}_{st} = \left( \begin{array}{cccc} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 0.5 & 0.5 \\ 0 & 0 & 0 & 1 \end{array} \right).\) (4.65)
```

So, the orthographic matrix used in DirectX is

```
\(\mathbf{P}_{0[1]} = \left( \begin{array}{cccc} \frac{2}{r-l} & 0 & 0 & \frac{r+l}{r-l} \\ 0 & \frac{2}{t-b} & 0 & \frac{t+b}{t-b} \\ 0 & 0 & \frac{1}{f-n} & -\frac{n}{f-n} \\ 0 & 0 & \frac{f}{f-n} & 1 \end{array} \right).\) (4.66)
```

which is normally presented in transposed form, as DirectX uses a row-major form for writing matrices.

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_119_0.png)

Figure 4.19. The notation used for deriving a perspective projection matrix. The point p is projected onto the plane z = -d, d > 0, which yields the projected point q. The projection is performed from the perspective of the camera's location, which in this case is the origin. The similar triangle used in the derivation is shown for the x-component at the right.

## 4.7.2 Perspective Projection

A more complex transform than orthographic projection is perspective projection, which is commonly used in most computer graphics applications. Here, parallel lines are generally not parallel after projection; rather, they may converge to a single point at their extreme. Perspective more closely matches how we perceive the world, i.e., objects farther away are smaller.

First, we shall present an instructive derivation for a perspective projection matrix that projects onto a plane z = -d, d > 0. We derive from world space to simplify understanding of how the matrix--view conversion proceeds. This derivation is followed by the more practical matrices used in, for example, OpenGL [885].

Assume that the camera (viewpoint) is located at the origin, and that we want to project a point, p, onto the plane z = -d, d > 0, yielding a new point q = (q_x, q_y, -d). This scenario is depicted in Figure 4.19. From the similar triangles shown in this figure, the following derivation, for the z-component of q, is obtained:

```
q_x / p_x = -d / p_z  <=>  q_x = -d p_x / p_z. (4.67)
```

The expressions for the other components of q are q_y = -d p_y / p_z, (obtained similarly to q_x), and q_z = -d. Together with the above formula, these give us the perspective projection matrix, P_p, as shown here:

```
P_p = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & -1/d & 0 \end{pmatrix}. (4.68)
```

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_120_0.png)

Figure 4.20. The matrix \(\mathbf{P}_p\) transforms the view frustum into the unit cube, which is called the canonical view volume.

That this matrix yields the correct perspective projection is confirmed by

```
\(\mathbf{q} = \mathbf{P}_p \mathbf{p} = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & -1/d & 0 \end{pmatrix} \begin{pmatrix} p_x \\ p_y \\ p_z \\ 1 \end{pmatrix} = \begin{pmatrix} p_x \\ p_y \\ p_z \\ -p_z/d \end{pmatrix} \Rightarrow \begin{pmatrix} -dp_x/p_z \\ -dp_y/p_z \\ -d \\ 1 \end{pmatrix} . \tag{4.69}\)
```

The last step comes from the fact that the whole vector is divided by the w-component (in this case $-p_z/d$), to get a 1 in the last position. The resulting z value is always $-d$ since we are projecting onto this plane.

Intuitively, it is easy to understand why homogeneous coordinates allow for perspective projection: the division step of the homogenization process is that it projects the point $(p_x, p_y, p_z)$ onto the plane $z = 1$.

As with the orthographic transformation, there is also a perspective transform that, rather than actually projecting onto a plane (which is noninvertible), transforms the view frustum into the canonical view volume described previously. Here the view frustum is assumed to start at $z = n$ and end at $z = f$, with $0 > n > f$. The rectangle at $z = n$ has the minimum corner at $(l, b, n)$ and the maximum corner at $(r, t, n)$. This is shown in Figure 4.20.

The parameters $(l, r, t, b, n, f)$ determine the view frustum of the camera. The horizontal field of view is determined by the angle between the left and the right planes (determined by $l$ and $r$) of the frustum. In the same manner, the vertical field of view is determined by the angle between the top and the bottom planes (determined by $t$ and $b$). The greater the field of view, the more the camera “sees.” Asymmetric frustra can be created by $r \neq -l$ or $t \neq -b$. Asymmetric frustra are, for example, used for stereo viewing and for virtual reality (Section 21.2.3).

The field of view is an important factor in providing a sense of the scene. The eye itself has a physical field of view compared to the computer screen. This relationship is

```
\(\phi = 2 \arctan(w / (2d)), \tag{4.70}\)
```
