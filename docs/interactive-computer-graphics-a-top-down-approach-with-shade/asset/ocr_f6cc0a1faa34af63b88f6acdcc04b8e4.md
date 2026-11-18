```
in vec4 color;
void main()
{
    gl_FragColor = color;
}
```

will take the interpolated colors from the rasterizer and assign them to fragments.

Let's return to the cube-shading example. The main change we have to make is to set up uniform variables for the light and material parameters. Thus, for the ambient component we might have an ambient light term and an ambient reflectivity given as

```
color4 light_ambient = color4(0.2, 0.2, 0.2, 1.0);
color4 material_ambient = color4(1.0, 0.0, 1.0, 1.0);
```

We compute the ambient product

```
color4 ambient_product = product(light_ambient, material_ambient);
```

We get these values to the shader as follows:

```
GLuint ambient_product_loc;
ambient_product_loc = glGetUniformLocation(program, "AmbientProduct");
glUniform4fv(ambient_product_loc, 4, ambient_product);
```

We can do the same for the rest of the uniform variables in the vertex shader. Note that the normal vector depends on more than one vertex and so cannot be computed in the shader, because the shader has the position information only for the vertex that initiated its execution.

There is an additional issue that has to do with the fact that the cube is rotating. As the cube rotates, the positions of all the vertices and all the normals to the surface change. When we first developed the program, we applied the rotation transformation in the application, and each time that the rotation matrix was updated we resent the vertices to the GPU. Later, we argued that it was far more efficient to send the rotation matrix to the shader and let the transformation be carried out in the GPU. The same is true with this example. We can send a projection matrix and a model-view matrix as uniform variables. This example has only one object, the cube, and thus the rotation matrix and the model-view matrix are identical. If we want to apply the rotation to the normal vector in the GPU, then we need to make the following change to the shader:

```
vec4 MN = ModelView*Normal;
vec3 N = normalize(MN.xyz);
```

The complete program is in Appendix A.