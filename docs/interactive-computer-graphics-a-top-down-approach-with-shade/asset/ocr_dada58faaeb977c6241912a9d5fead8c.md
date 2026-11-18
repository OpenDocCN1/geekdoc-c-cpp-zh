![](bbox=[0.05, 0.11, 0.38, 0.29])

FIGURE 5.30 Edge normals.

normals have been assigned to all the vertices. OpenGL has then computed shades for the vertices and has interpolated these shades over the faces of the polygons. Color Plate 21 contains another illustration of the smooth shading provided by OpenGL. We used this color cube as an example in both Chapters 2 and 3, and the programs are in Appendix A. The eight vertices are colored black, white, red, green, blue, cyan, magenta, and yellow. Once smooth shading is enabled, OpenGL interpolates the colors across the faces of the polygons automatically.

# 5.5.3 Phong Shading

Even the smoothness introduced by Gouraud shading may not prevent the appearance of Mach bands. Phong proposed that instead of interpolating vertex intensities, as we do in Gouraud shading, we interpolate normals across each polygon. Consider a polygon that shares edges and vertices with other polygons in the mesh, as shown in Figure 5.30. We can compute vertex normals by interpolating over the normals of the polygons that share the vertex. Next, we can use interpolation, as we did in Chapter 3, to interpolate the normals over the polygon. Consider Figure 5.31. We can use the interpolated normals at vertices A and B to interpolate normals along the edge between them:

![](bbox=[0.71, 0.49, 0.92, 0.63])

FIGURE 5.31 Interpolation of normals in Phong shading.

```
$$n_C(\alpha) = (1 - \alpha)n_A + \alpha n_B.$$
```

We can do a similar interpolation on all the edges. The normal at any interior point can be obtained from points on the edges by

```
$$n(\alpha, \beta) = (1 - \beta)n_C + \beta n_D.$$
```

Once we have the normal at each point, we can make an independent shading calculation. Usually, this process can be combined with rasterization of the polygon. Until recently, Phong shading could only be carried out off-line because it requires the interpolation of normals across each polygon. In terms of the pipeline, Phong shading