with the following intermediate calculations:

```
\mathbf{c}_{cool} = (0, 0, 0.55) + 0.25 \mathbf{c}_{surface}, \\
\mathbf{c}_{warm} = (0.3, 0.3, 0) + 0.25 \mathbf{c}_{surface}, \\
\mathbf{c}_{highlight} = (2, 2, 2), \\
\mathbf{r}_i = 2(\mathbf{n} \cdot \mathbf{l}_i)\mathbf{n} - \mathbf{l}_i, \\
s_i = (100(\mathbf{r}_i \cdot \mathbf{v}) - 97)^{\text{+}}.
```

This formulation fits the multi-light structure in Equation 5.6, repeated here for convenience:

```
\mathbf{c}_{shaded} = f_{unit}(\mathbf{n}, \mathbf{v}) + \sum_{i=1}^{n} (\mathbf{l} \cdot \mathbf{n})^+ \mathbf{c}_{light, i} f_{lit}(\mathbf{l}_i, \mathbf{n}, \mathbf{v}).
```

The lit and unit terms in this case are

```
f_{unit}(\mathbf{l}, \mathbf{n}, \mathbf{v}) = \frac{1}{2} \mathbf{c}_{cool}, \\
f_{lit}(\mathbf{l}_i, \mathbf{n}, \mathbf{v}) = s_i \mathbf{c}_{highlight} + (1 - s_i) \mathbf{c}_{warm}.
```

with the cool color's unit contribution adjusted to make results look more like the original equation.

In most typical rendering applications, varying values for material properties such as $\mathbf{c}_{surface}$ would be stored in vertex data or, more commonly, in textures (Chapter 6). However, to keep this example implementation simple, we will assume that $\mathbf{c}_{surface}$ is constant across the model.

This implementation will use the shader's dynamic branching capabilities to loop over all light sources. While this straightforward approach can work well for reasonably simple scenes, it does not scale well to large and geometrically complex scenes with many light sources. Rendering techniques to efficiently handle large light counts will be covered in Chapter 20. Also, in the interest of simplicity, we will only support one type of light source: point lights. Although the implementation is quite simple, it follows the best practices covered earlier.

Shading models are not implemented in isolation, but in the context of a larger rendering framework. This example is implemented inside a simple WebGL 2 application, modified from the “Phong-shaded Cube” WebGL 2 sample by Tarek Sherif [1623], but the same principles apply to more complex frameworks as well.

We will be discussing some samples of GLSL shader code and JavaScript WebGL calls from the application. The intent is not to teach the specifics of the WebGL API but to show general implementation principles. We will go through the implementation in “inside out” order, starting with the pixel shader, then the vertex shader, and finally the application-side graphics API calls.

Before the shader code proper, the shader source includes definitions of the shader inputs and outputs. As discussed earlier in Section 3.3, using GLSL terminology,