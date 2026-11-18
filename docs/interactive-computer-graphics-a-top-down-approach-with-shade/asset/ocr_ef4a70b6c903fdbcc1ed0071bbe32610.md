![](bbox=[0.06, 0.11, 0.82, 0.26])

that is done on a fragment-by-fragment basis. Texture coordinates are handled much like normals and colors. They are associated with vertices through the OpenGL state, and the required texture values can then be obtained by interpolating the texture coordinates at the vertices across polygons.

# 7.6.1 Two-Dimensional Texture Mapping

Texture mapping requires interaction among the application program, the vertex shader, and the fragment shader. There are three basic steps. First, we must form a texture image and place it in texture memory on the GPU. Second, we must assign texture coordinates to each fragment. Finally, we must apply the texture to each fragment. Each of these steps can be accomplished in multiple ways, and there are many parameters that we can use to control the process. As texture mapping has become more important and GPUs have evolved to support more texture-mapping options, APIs have added more and more texture-mapping functions.

# 7.6.2 Texture Objects

In early versions of OpenGL, there was only a single texture, the current texture, that existed at any time. Each time that a different texture was needed—for example, if we wanted to apply different textures to different surfaces in the same scene—we had to set up a new texture map. This process was very inefficient. Each time another texture image was needed, it had to be loaded into texture memory, replacing the texels that were already there.

In a manner analogous to having multiple program objects, texture objects allow the application program to define objects that consist of the texture array and the various texture parameters that control its application to surfaces. As long as there is sufficient memory to retain them, these objects reside in texture memory.

We create a two-dimensional texture object by first getting some unused identifiers by calling glGenTextures. For a single texture, we could use the following code:

```
GLuint etex[1];
glGenTextures(1, etex);
```