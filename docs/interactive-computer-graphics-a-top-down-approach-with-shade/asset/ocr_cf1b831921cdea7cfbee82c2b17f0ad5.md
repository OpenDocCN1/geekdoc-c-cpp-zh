![](bbox=[0.32, 0.11, 0.62, 0.25])

# FIGURE 11.30 Voxel cell.

![](bbox=[0.32, 0.315, 0.92, 0.485])

# FIGURE 11.31 Vertex colorings.

that approximates a surface by generating a set of three-dimensional triangles, each of which is an approximation to a piece of the isosurface.

We have assumed that our voxel values ($f_{ijk}$) are on a regular three-dimensional grid that passes through the centers of the voxels. If they are not, we can use an interpolation scheme to obtain values on such a grid. Eight adjacent grid points specify a three-dimensional cell, as shown in Figure 11.30. Vertex $(i, j, k)$ of the cell is assigned the data value $f_{ijk}$. We can now look for parts of isosurfaces that pass through each of these cells, based on only the values at the vertices.

For a given isosurface value $c$, we can color the vertices of each cell black or white, depending on whether the value at the vertex is greater than or less than $c$. There are $256 = 2^8$ possible vertex colorings, but, once we account for symmetries, there are only the 14 unique cases shown in Figure 11.31. Using the simplest interpretation of the data, we can generate the points of intersection between the surface and the edges of the cubes by linear interpolation between the values at the vertices. Finally, we can use the triangular polygons to tessellate these intersections, forming pieces of a tri-