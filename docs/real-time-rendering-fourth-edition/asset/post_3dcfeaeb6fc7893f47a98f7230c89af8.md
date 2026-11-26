
where \(\phi\) is the field of view, \(w\) is the width of the object perpendicular to the line of sight, and \(d\) is the distance to the object. For example, a 25-inch monitor is about 22 inches wide. At 12 inches away, the horizontal field of view is 85 degrees; at 20 inches, it is 58 degrees; at 30 inches, 40 degrees. This same formula can be used to convert from camera lens size to field of view, e.g., a standard 50mm lens for a 35mm camera (which has a 36mm wide frame size) gives \(\phi = 2 \arctan(36/(2 \cdot 50)) \approx 39.6\) degrees.

Using a narrower field of view compared to the physical setup will lessen the perspective effect, as the viewer will be zoomed in on the scene. Setting a wider field of view will make objects appear distorted (like using a wide angle camera lens), especially near the screen’s edges, and will exaggerate the scale of nearby objects. However, a wider field of view gives the viewer a sense that objects are larger and more immersive, and has the advantage of giving the user more information about the surroundings.

The perspective transform matrix that transforms the frustum into a unit cube is given by Equation 4.71:

```
\(\mathbf{P}_p = \begin{pmatrix} \frac{2n}{r-l} & 0 & -\frac{r+l}{f-b} & 0 \\ 0 & \frac{2n}{t-b} & -\frac{t+b}{f-b} & 0 \\ 0 & 0 & \frac{f+n}{f-n} & -\frac{2fn}{f-n} \\ 0 & 0 & 1 & 0 \end{pmatrix}.\)
(4.71)
```

After applying this transform to a point, we will get another point \(\mathbf{q} = (q_x, q_y, q_z, q_w)^T\). The \(w\)-component, \(q_w\), of this point will (most often) be nonzero and not equal to one. To get the projected point, \(\mathbf{p}\), we need to divide by \(q_w\), i.e.,

```
\(\mathbf{p} = (q_x/q_w, q_y/q_w, q_z/q_w, 1).\)
(4.72)
```

The matrix \(\mathbf{P}_p\) always sees to it that \(z = f\) maps to +1 and \(z = n\) maps to -1.

Objects beyond the far plane will be clipped and so will not appear in the scene.

The perspective projection can handle a far plane taken to infinity, which makes Equation 4.71 become

```
\(\mathbf{P}_p = \begin{pmatrix} \frac{2n}{r-l} & 0 & \frac{r+l}{f-b} & 0 \\ 0 & \frac{2n}{t-b} & \frac{t+b}{f-b} & 0 \\ 0 & 0 & 1 & -2n \\ 0 & 0 & 1 & 0 \end{pmatrix}.\)
(4.73)
```

To sum up, the perspective transform (in any form), \(\mathbf{P}_p\) is applied, followed by clipping and homogenization (division by \(w\)), which results in normalized device coordinates.

To get the perspective transform used in OpenGL, first multiply with S(1, 1, -1, 1), for the same reasons as for the orthographic transform. This simply negates the values in the third column of Equation 4.71. After this mirroring transform has been applied, the near and far values are entered as positive values, with 0 < n' < f', as they would traditionally be presented to the user. However, they still represent distances along the world's negative z-axis, which is the direction of view. For reference purposes, here is the OpenGL z-axis equation:

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_122_0.png)

A simpler setup is to provide just the vertical field of view, \(\phi\), the aspect ratio \(a = w/h\) (where \(w \times h\) is the screen resolution), \(n'\), and \(f'\). This results in

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_122_1.png)

where \(c = 1.0/\tan(\phi/2)\). This matrix does exactly what the old `gluPerspective()` did, which is part of the OpenGL Utility Library (GLU).

Some APIs (e.g., DirectX) map the near plane to \(z=0\) (instead of \(z=-1\)) and the far plane to \(z=1\). In addition, DirectX uses a left-handed coordinate system to define its projection matrix. This means DirectX looks along the positive z-axis and presents the near and far values as positive numbers. Here is the DirectX equation:

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_122_2.png)

DirectX uses row-major form in its documentation, so this matrix is normally presented in transposed form.

One effect of using a perspective transformation is that the computed depth value does not vary linearly with the input \(p_z\) value. Using any of Equations 4.74-4.76 to

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_123_0.png)

Figure 4.21. The effect of varying the distance of the near plane from the origin. The distance \( f' - n' \) is kept constant at 100. As the near plane becomes closer to the origin, points near the far plane use a smaller range of the normalized device coordinate (NDC) depth space. This has the effect of making the z-buffer less accurate at greater distances.

multiply with a point p, we can see that

```
v = Pp = 
\left( \begin{array}{c} \cdots \\ dp_z + e \\ \pm p_z \end{array} \right), 
(4.77)
```

where the details of \( v_x \) and \( v_y \) have been omitted, and the constants \( d \) and \( e \) depend on the chosen matrix. If we use Equation 4.74, for example, then \( d = -(f' + n')/(f' - n') \), \( e = -2f'n'/(f' - n') \), and \( v_z = -p_z \). To obtain the depth in normalized device coordinates (NDC), we need to divide by the \( w \)-component, which results in

```
z_{NDC} = \frac{dp_z + e}{-p_z} = d - \frac{e}{p_z}, 
(4.78)
```

where \( z_{NDC} \in [-1, +1] \) for the OpenGL projection. As can be seen, the output depth \( z_{NDC} \) is inversely proportional to the input depth \( p_z \).

For example, if \( n' = 10 \) and \( f' = 110 \) (using the OpenGL terminology), when \( p_z \) is 60 units down the negative \( z \)-axis (i.e. the halfway point) the normalized device coordinate depth value is 0.833, not 0. Figure 4.21 shows the effect of varying the distance of the near plane from the origin. Placement of the near and far planes affects the precision of the z-buffer. This effect is discussed further in Section 28.7.

There are several ways to increase the depth precision. A common method, which we call _reversed z_, is to store \( 1.0 - z_{NDC} \) [978] either with floating point depth or with integers. A comparison is shown in Figure 4.22. Reed [1472] shows with simulations

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_124_0.png)

Figure 4.22. Different ways to set up the depth buffer with the DirectX transform, i.e., \( z_{NDC} \in [0, +1] \). Top left: standard floating point depth buffer with 4 bits of precision with the 15 marks on the y-axis. Top right: floating point depth buffer with 4 bits of precision with the 15 marks on the y-axis. Bottom left: same as top left, but with 3 exponent bits and 3 mantissa bits for floating point depth. Bottom right: reversed floating point depth, i.e., \( 1 - z_{NDC} \), with a much better distribution as a result. (Illustrations courtesy of Nathan Reed.)

that using a floating point buffer with reversed z provides the best accuracy, and this is also the preferred method for integer depth buffers (which usually have 24 bits per depth). For the standard mapping (i.e., non-reversed z), separating the projection matrix in the transform decreases the error rate, as suggested by Upchurch and Desbrun [1803]. For example, it can be better to use P(Mp) than Tp, where T = PM. Also, in the range of [0.5, 1.0], fp32 and int24 are quite similar in accuracy, since fp32 has a 23-bit mantissa. The reason for having zNDC proportional to \(1/p_z\) is that it makes rasterization and compression of depth more successful, which is discussed more in Section 23.7.

Lloyd [1063] proposed to use a logarithm of the depth values to improve precision for shadow maps. Lauritzen et al. [991] use the previous frame's z-buffer to determine a maximum near plane and minimum far plane. For screen-space depth, Kemen [881] proposes to use the following remapping per vertex:

```
\( z = w \left( \log_2 \left( \max(10^{-6}, 1+w) \right) f_e - 1 \right), \quad [\text{OpenGL}] \)
\( z = w \log_2 \left( \max(10^{-6}, 1+w) \right) f_e / 2, \quad [\text{DirectX}] \) (4.79)
```

where w is the u-value of the vertex after the projection matrix, and z is the output z from the vertex shader. The constant \( f_e \) is \( f_e = 2/\log(f+1) \), where f is the far plane. When this transform is applied in the vertex shader only, depth will still be interpolated linearly over the triangle by the GPU in between the nonlinearly transformed depths at vertices (Equation 4.79). Since the logarithm is a monotonic
