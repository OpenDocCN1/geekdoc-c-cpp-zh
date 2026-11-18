
We also want

|r| = 1.

If \(\theta_i = \theta_r\), then

cos \(\theta_i\) = cos \(\theta_r\).

Using the dot product, the angle condition is

cos \(\theta_i\) = l · n = cos \(\theta_r\) = n · r.

The coplanar condition implies that we can write **r** as a linear combination of l and n:

**r** = \(\alpha\)l + \(\beta\)n.

Taking the dot product with n, we find that

n · r = \(\alpha\)l · n + \(\beta\)l · n.

We can get a second condition between \(\alpha\) and \(\beta\) from our requirement that **r** also be of unit length; thus,

1 = r · r = \(\alpha^2\) + 2\(\alpha\beta\)l · n + \(\beta^2\).

Solving these two equations, we find that

**r** = 2(l · n)n - l.

Some of the shaders we develop will use this calculation to compute a reflection vector for use in the application; others that need the reflection vector only in a shader can use the GLSL reflect function to compute it. Methods such as environment maps will use the reflected-view vector (see Exercise 5.26) that is used to determine what a viewer would see if she looked at a reflecting surface such as a highly polished sphere.

## 5.5 POLYGONAL SHADING

Assuming that we can compute normal vectors, given a set of light sources and a viewer, the lighting models that we have developed can be applied at every point on a surface. Unfortunately, even if we have simple equations to determine normal vectors, as we did in our example of a sphere (Section 5.4), the amount of computation required can be large. We have already seen many of the advantages of using polygonal models for our objects. A further advantage is that for flat polygons, we can significantly reduce the work required for shading. Most graphics systems, including

![](img/35e619ad054ed9864569136343c33f02_307_0.png)

**FIGURE 5.23** Polygonal mesh.

![](img/35e619ad054ed9864569136343c33f02_307_1.png)

**FIGURE 5.24** Distant source and viewer.

OpenGL, exploit the efficiencies possible for rendering flat polygons by decomposing curved surfaces into many small, flat polygons.

Consider a polygonal mesh, such as that shown in Figure 5.23, where each polygon is flat and thus has a well-defined normal vector. We consider three ways to shade the polygons: flat shading, smooth or Gouraud shading, and Phong shading.

### 5.5.1 Flat Shading

The three vectors—l, n, and v—can vary as we move from point to point on a surface. For a flat polygon, however, n is constant. If we assume a distant viewer, v is constant over the polygon. Finally, if the light source is distant, l is constant. Here distant could be interpreted in the strict sense of meaning that the source is at infinity. The necessary adjustments, such as changing the location of the source to the direction of the source, could then be made to the shading equations and to their implementation. Distant could also be interpreted in terms of the size of the polygon relative to how far the polygon is from the source or viewer, as shown in Figure 5.24. Graphics systems or user programs often exploit this definition.

If the three vectors are constant, then the shading calculation needs to be carried out once only for each polygon, and each point on the polygon is assigned the same shade. This technique is known as flat, or constant, shading.

Flat shading will show differences in shading among the polygons in our mesh. If the light sources and viewer are near the polygon, the vectors l and v will be dif-

![](img/35e619ad054ed9864569136343c33f02_308_0.png)

ferent for each polygon. However, if our polygonal mesh has been designed to model a smooth surface, flat shading will almost always be disappointing because we can see even small differences in shading between adjacent polygons, as shown in Figure 5.25. The human visual system has a remarkable sensitivity to small differences in light intensity, due to a property known as **lateral inhibition**. If we see an increasing sequence of intensities, as is shown in Figure 5.26, we perceive the increases in brightness as overshooting on one side of an intensity step and undershooting on the other, as shown in Figure 5.27. We see stripes, known as **Mach bands**, along the edges. This phenomenon is a consequence of how the cones in the eye are connected to the optic nerve, and there is little that we can do to avoid it, other than to look for smoother shading techniques that do not produce large differences in shades at the edges of polygons.

![](img/35e619ad054ed9864569136343c33f02_308_1.png)

### 5.5.2 Smooth and Gouraud Shading

In our rotating-cube example of Section 3.12, we saw that the rasterizer interpolates colors assigned to vertices across a polygon. Suppose that the lighting calculation is made at each vertex using the material properties and the vectors n, v, and l computed for each vertex. Thus, each vertex will have its own color that the rasterizer can use to interpolate a shade for each fragment. Note that if the light source is distant, and either the viewer is distant or there are no specular reflections, then smooth (or interpolative) shading shades a polygon in a constant color.

![](img/35e619ad054ed9864569136343c33f02_308_2.png)

![](img/35e619ad054ed9864569136343c33f02_309_0.png)

FIGURE 5.28 Normals near interior vertex.

If we consider our mesh, the idea of a normal existing at a vertex should cause concern to anyone worried about mathematical correctness. Because multiple polygons meet at interior vertices of the mesh, each of which has its own normal, the normal at the vertex is discontinuous. Although this situation might complicate the mathematics, Gouraud realized that the normal at the vertex could be defined in such a way as to achieve smoother shading through interpolation. Consider an interior vertex, as shown in Figure 5.28, where four polygons meet. Each has its own normal. In **Gouraud shading**, we define the normal at a vertex to be the normalized average of the normals of the polygons that share the vertex. For our example, the **vertex normal** is given by

```
n = \frac{n_1 + n_2 + n_3 + n_4}{|n_1 + n_2 + n_3 + n_4|}
```

From an OpenGL perspective, Gouraud shading is deceptively simple. We need only to set the vertex normals correctly. Often, the literature makes no distinction between smooth and Gouraud shading. However, the lack of a distinction causes a problem: How do we find the normals that we should average together? If our program is linear, specifying a list of vertices (and other properties), do we not have the necessary information about which polygons share a vertex? What we need, of course, is a data structure for representing the mesh. Traversing this data structure can generate the vertices with the averaged normals. Such a data structure should contain, at a minimum, polygons, vertices, normals, and material properties. One possible structure is the one shown in Figure 5.29. The key information that must be represented in the data structure is which polygons meet at each vertex.

Color Plates 4 and 5 show the shading effects available in OpenGL. In Color Plate 4, there is a single light source, but each polygon has been rendered with a single shade (constant shading), computed using the Phong model. In Color Plate 5,

![](img/35e619ad054ed9864569136343c33f02_309_1.png)

FIGURE 5.29 Mesh data structure.

![](img/35e619ad054ed9864569136343c33f02_310_0.png)

FIGURE 5.30 Edge normals.

normals have been assigned to all the vertices. OpenGL has then computed shades for the vertices and has interpolated these shades over the faces of the polygons. Color Plate 21 contains another illustration of the smooth shading provided by OpenGL. We used this color cube as an example in both Chapters 2 and 3, and the programs are in Appendix A. The eight vertices are colored black, white, red, green, blue, cyan, magenta, and yellow. Once smooth shading is enabled, OpenGL interpolates the colors across the faces of the polygons automatically.

### 5.5.3 Phong Shading

Even the smoothness introduced by Gouraud shading may not prevent the appearance of Mach bands. Phong proposed that instead of interpolating vertex intensities, as we do in Gouraud shading, we interpolate normals across each polygon. Consider a polygon that shares edges and vertices with other polygons in the mesh, as shown in Figure 5.30. We can compute vertex normals by interpolating over the normals of the polygons that share the vertex. Next, we can use interpolation, as we did in Chapter 3, to interpolate the normals over the polygon. Consider Figure 5.31. We can use the interpolated normals at vertices A and B to interpolate normals along the edge between them:

![](img/35e619ad054ed9864569136343c33f02_310_1.png)

FIGURE 5.31 Interpolation of normals in Phong shading.

```
$$n_C(\alpha) = (1 - \alpha)n_A + \alpha n_B.$$
```

We can do a similar interpolation on all the edges. The normal at any interior point can be obtained from points on the edges by

```
$$n(\alpha, \beta) = (1 - \beta)n_C + \beta n_D.$$
```

Once we have the normal at each point, we can make an independent shading calculation. Usually, this process can be combined with rasterization of the polygon. Until recently, Phong shading could only be carried out off-line because it requires the interpolation of normals across each polygon. In terms of the pipeline, Phong shading
