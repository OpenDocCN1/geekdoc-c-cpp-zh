![](bbox=[0.06, 0.12, 0.65, 0.25])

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
\(\beta = - \frac{2 \ near \ * \ far}{near - fair},\)
```

then the plane \( z = -near \) is mapped to the plane \( z'' = -1 \), the plane \( z = -far \) is mapped to the plane \( z'' = 1 \), and we have our canonical clipping volume. Figure 4.39 shows this transformation and the distortion to a cube within the volume. Thus, \(\mathbf{N}\) has transformed the viewing frustum to a right parallelepiped, and an orthographic projection in the transformed volume yields the same image as does the perspective projection. The matrix \(\mathbf{N}\) is called the **perspective-normalization matrix**. The mapping

```
\( z'' = - \left( \alpha + \frac{\beta}{z} \right)\)
```

is nonlinear but preserves the ordering of depths. Thus, if \( z_1 \) and \( z_2 \) are the depths of two points within the original viewing volume and

```
\( z_1 > z_2 \).
```