
texel array: OpenGL allows us to create a series of texture arrays at reduced sizes, it will then automatically use the appropriate size. For a 64 × 64 original array, we can set up 32 × 32, 16 × 16, 8 × 8, 4 × 4, 2 × 2, and 1 × 1 arrays for the current texture object by executing the function call

```
glGenerateMipmap(GL_TEXTURE_2D);
```

We can also set up the maps directly using the level parameter in glTexImage2D. This parameter is the level in the mipmap hierarchy for the specified texture array. Thus, level 0 refers to the original image, level 1 to the image at half resolution, and so on. However, we can give a pointer to any image in different calls to glTexImage2D and thus can have entirely different images used at different levels of the mipmap hierarchy. These mipmaps are invoked automatically if we specify

```
glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_NEAREST_MIPMAP_NEAREST);
```

This option asks OpenGL to use point sampling with the best mipmap. We can also do filtering within the best mipmap (GL_NEAREST_MIPMAP_LINEAR), point sampling using linear filtering between mipmaps (GL_LINEAR_MIPMAP_NEAREST), or both filters (GL_LINEAR_MIPMAP_LINEAR). Figure 7.22 shows the differences in mapping a texture using the nearest texel, linear filtering, and mipmapping, both with using the nearest texel and with linear filtering. The object is a quadrilateral that appears almost as a triangle when shown in perspective. The texture is a series of black and white lines that is applied so that the lines converge at the far side of the quadrilateral. Note that this texture map, because of its regularity, shows dramatic aliasing effects. The use of the nearest texel shows moiré patterns and jaggedness in the lines. Using linear filtering makes the lines smoother, but there are still clear moiré patterns. The texels between the black and white stripes are gray because of the filtering. Mipmapping also replaces many of the blacks and whites of the two-color patterns with grays that are the average of the two color values. For the parts of the object that are farthest from the viewer, the texels are gray and blend with the background. The mipmapped texture using the nearest texel in the proper mipmap still shows the jaggedness that is smoothed out when we use linear filtering with the mipmap. Advances in the speed of graphics processors (GPUs) and the inclusion of large amounts of texture memory in these GPUs often allows applications to use filtering and mipmapping without a performance penalty.

A final issue in using textures in OpenGL is the interaction between texture and shading. For RGB colors, there are multiple options. The texture can modulate the shade that we would have assigned without texture mapping by multiplying the color components of the texture by the color components from the shader. We could let the color of the texture totally determine the color of a fragment—a technique called decaling. These and other options are easily implemented in the fragment shader.

![](img/35e619ad054ed9864569136343c33f02_415_0.png)

FIGURE 7.22 Texture mapping to a quadrilateral. (a) Point sampling. (b) Linear filtering. (c) Mipmapping point sampling. (d) Mipmapping linear filtering.

### 7.6.6 Working with Texture Coordinates

Our examples so far have assumed implicitly that we know how to assign texture coordinates. If we work with rectangular polygons of the same size, then it is fairly easy to assign coordinates. We can also use the fact that texture coordinates can be stored as one-, two-, three-, or four-dimensional arrays, just as are vertices. Thus, texture coordinates can be transformed by matrices and manipulated in the same manner as we transformed positions with the model-view and projection matrices. We can use a texture matrix to scale and orient textures and to create effects in which the texture moves with the object, the camera, or the lights.

However, if the set of polygons is an approximation to a curved object, then assigning texture coordinates is far more difficult.

![](img/35e619ad054ed9864569136343c33f02_416_0.png)

FIGURE 7.23 Polygonal model of Utah teapot.

![](img/35e619ad054ed9864569136343c33f02_416_1.png)

FIGURE 7.24 Texture-mapped Utah teapot.

Consider the polygonal approximation of the Utah teapot⁴ in Figure 7.23. Although the model uses only quadrilaterals, these quadrilaterals differ in size, with smaller quadrilaterals in areas where the object has higher curvature and larger quadrilaterals in flatter areas. Figure 7.24 shows our checkerboard texture mapped to the teapot without making any adjustment for the different sizes of the polygons. As we can see, by assigning the same set of texture coordinates to each polygon, the texture mapping process adjusts to the individual sizes of the polygons by scaling the texture map as needed. Hence, in areas such as the handle, where many small polygons are needed to give a good approximation to the curved surface, the black and white boxes are small compared to those on the body of the teapot. In some applications, these patterns are acceptable. However, if all surfaces of the teapot were made from the same material, we would expect to see the same pattern on all its parts. In principle, we could use the texture matrix to scale texture coordinates to achieve the desired display. However, in practice, it is almost impossible to determine the necessary information from the model to form the matrix.

One solution to this problem is to generate texture coordinates for each vertex in terms of the distance from a plane in either eye coordinates or object coordinates. Mathematically, each texture coordinate is given as a linear combination of the homogeneous coordinate values. Thus, for s and t,

s = a_x x + b_y y + c_z z + d_w w,
t = a_x x + b_y y + c_z z + d_w w.

4. We shall discuss the Utah teapot in detail in Chapter 10.

![](img/35e619ad054ed9864569136343c33f02_417_0.png)

![](img/35e619ad054ed9864569136343c33f02_417_1.png)

FIGURE 7.25 Teapot using texture coordinate generation. (a) In object coordinates. (b) In eye coordinates.

Figure 7.25(a) shows the teapot with texture coordinate generation in object space. Figure 7.25(b) uses the same equations but with the calculations in eye space. By doing the calculation in object space, the texture is fixed to the object and thus will rotate with the object. Using eye space, the texture pattern changes as we apply transformations to the object and give the illusion of the object moving through a texture field. One of the important applications of this technique is in terrain generation and mapping. We can map surface features as textures directly onto a three-dimensional mesh.

### 7.6.7 Multitexturing

Thus far, we have looked at applying a single texture to an object. However, there are many surface rendering effects that can be implemented by more than a single application of a texture. For example, suppose that we want to apply a shadow to an object whose surface shades are themselves determined by a texture map. We could use a texture map for the shadow, but if there were only a single texture application, this method would not work.

![](img/35e619ad054ed9864569136343c33f02_418_0.png)

If, instead, we have multiple texture units as in Figure 7.26, then we can accomplish this task. Each unit acts as an independent texturing stage starting with the results of the previous stage. This facility is supported in recent versions of OpenGL.

Suppose that we want to use two texture units. We can define two texture objects as part of our initialization. We then activate each in turn and decide how its texture should be applied. The usual code is of the form

```
glActiveTexture(GL_TEXTURE0); /* unit 0 */
glBindTexture(GL_TEXTURE_2D, object0);
/* how to apply texture 0 */
glActiveTexture(GL_TEXTURE1); /* unit 1 */
glBindTexture(GL_TEXTURE_2D, object1);
/* how to apply texture 1 */
```

Each texture unit can use different texture coordinates, and the application needs to provide those texture coordinates for each unit.

## 7.7 TEXTURE GENERATION

One of the most powerful uses of texture mapping is to provide detail without generating numerous geometric objects. High-end graphics systems can do two-dimensional texture mapping in real time: for every frame, the texture is mapped to objects as part of the rendering process at almost the same rate as non-texture-mapped objects are processed. Graphics boards for personal computers now contain a significant amount of texture memory and allow game developers to use texture mapping to create complex animated environments.

If, for example, we want to simulate grass in a scene, we can texture map an image of grass that we might have obtained by, say, scanning a photograph, faster than we can generate two- or three-dimensional objects that look like grass. In mapping applications, rather than generating realistic surface detail for terrain, we can digitize a real map and paint it on a three-dimensional surface model by texture mapping.

We can also look on procedural methods for determining texture patterns. Of particular interest are patterns that we see in nature, such as the textures of sand, grass, or minerals. These textures show both structure (regular patterns) and considerable randomness. Most approaches to generating such textures algorithmically start with a random-number generator and process its output, as shown in Figure 7.27. We shall study procedural noise in detail in Chapter 9.
