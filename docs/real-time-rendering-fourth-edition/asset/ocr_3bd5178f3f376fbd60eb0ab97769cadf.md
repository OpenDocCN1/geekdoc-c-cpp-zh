![](bbox=[0.11, 0.1, 0.88, 0.3])

Figure 7.3. Left: A light source, located at l, casts a shadow onto the plane y = 0. The vertex v is projected onto the plane. The projected point is called p. The similar triangles used for the derivation of the projection matrix. Right: The shadow is being cast onto a plane, \(\pi : \mathbf{n} \cdot \mathbf{x} + d = 0\).

In the general case, the plane onto which the shadows should be cast is not the plane y = 0, but instead \(\pi : \mathbf{n} \cdot \mathbf{x} + d = 0\). This case is depicted in the right part of Figure 7.3. The goal is again to find a matrix that projects v down to p. To this end, the ray emanating at l, which goes through v, is intersected by the plane \(\pi\). This yields the projected point p:

```
\(\mathbf{p} = \mathbf{l} - \frac{d + \mathbf{n} \cdot \mathbf{l}}{\mathbf{n} \cdot (\mathbf{v} - \mathbf{l})} (\mathbf{v} - \mathbf{l}).\) (7.3)
```

This equation can be converted into a projection matrix, shown in Equation 7.4, which satisfies \(\mathbf{Mv} = \mathbf{p}\):

```
\(\mathbf{M} = \begin{pmatrix} \mathbf{n} \cdot \mathbf{l} + d - l_x n_x & -l_y n_x & -l_z n_x & -l_x d \\ -l_x n_y & \mathbf{n} \cdot \mathbf{l} + d - l_y n_y & -l_z n_y & -l_y d \\ -l_x n_z & -l_y n_z & \mathbf{n} \cdot \mathbf{l} + d - l_z n_z & -l_z d \\ -n_x & -n_y & -n_z & \mathbf{n} \cdot \mathbf{l} \end{pmatrix}.\) (7.4)
```

As expected, this matrix turns into the matrix in Equation 7.2 if the plane is y = 0, that is, \(\mathbf{n} = (0, 1, 0)\) and d = 0.

To render the shadow, simply apply this matrix to the objects that should cast shadows on the plane \(\pi\), and render this projected object with a dark color and no illumination. In practice, you have to take measures to avoid allowing the projected triangles to be rendered beneath the surface receiving them. One method is to add some bias to the plane we project upon, so that the shadow triangles are always rendered in front of the surface.

A safer method is to draw the ground plane first, then draw the projected triangles with the z-buffer off, then render the rest of the geometry as usual. The projected