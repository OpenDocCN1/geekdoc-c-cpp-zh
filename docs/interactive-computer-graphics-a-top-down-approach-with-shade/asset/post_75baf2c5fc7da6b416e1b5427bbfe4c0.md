
### 6.10.2 OpenGL and Concave Polygons

Because OpenGL only renders triangles, which are always flat and convex, we still have the problem of what to do with more general polygons. One approach is to work with the application to ensure that they only generate triangles. Another is to provide software that can tessellate a given polygon into flat convex polygons, usually triangles. There are many ways to divide a given polygon into triangles. A good tessellation should not produce triangles that are long and thin; it should, if possible, produce sets of triangles that can use supported features, such as triangle strips and triangle fans.

![](img/35e619ad054ed9864569136343c33f02_360_0.png)

Let's consider one approach to tessellating or triangularizing an arbitrary simple polygon with n vertices. From the construction, it will be clear that we always obtain a triangularization using exactly n − 2 triangles. We assume our polygon is specified by an ordered list of vertices v0, v1, ... , vn−1. Thus, there is an edge from v0 to v1, from v1 to v2, and finally from vn−1 to v0. The first step is to find the left-most vertex, vp, that requires a simple scan of the x components of the vertices. Let vj−1 and vj+1 be the two neighbors of vj (where the indices are computed modulo n). These three vertices form the triangle vj−1, vj, vj+1. If the situation is as in Figure 6.36, then we can proceed recursively by removing vj from the original list and we will have a triangle and a polygon with n − 1 vertices.

![](img/35e619ad054ed9864569136343c33f02_360_1.png)

However, because the polygon may not be convex, the line segment from vj−1 to vj+1 can cross other edges, as shown in Figure 6.37. We can test for this case by checking if any of the other vertices lie to the left of the line segment and inside the triangle determined by vj−1, vj, vj+1. If we connect vj to the left-most of these vertices, we split the original triangle into two polygons (as in Figure 6.38), each of which has at least two vertices fewer than the original triangle. Using the leftmost vertex ensures that the two polygons are simple. Hence, we can proceed recursively with these two triangles, knowing that in the end we will have all triangles.

![](img/35e619ad054ed9864569136343c33f02_360_2.png)

Note that the worst-case performance of this method occurs when there are no vertices in the triangle formed by vj−1, vj, vj+1. We require O(n) tests to make sure that this is the case and it is then we remove only one vertex from the original polygon. Consequently, the worst-case performance is O(n^2). However, if we know in advance that the polygon is convex, these tests are not needed and the method is O(n). The best performance in general occurs when the splitting results in two polygons with an equal number of vertices. If such a split occurs on each step, the method would be O(n log n). The Suggested Readings at the end of the chapter include methods that are guaranteed to be O(n log n), but they are more complex than the method outlined here. In practice, we rarely work with polygons with so many vertices that we need the more complex methods.

### 6.10.3 Fill and Sort

A different approach to rasterization of polygons starts with the idea of a polygon processor: a black box whose inputs are the vertices for a set of two-dimensional polygons and whose output is a frame buffer with the correct pixels set. Suppose that we consider filling each polygon with a constant color—a choice we make only to clarify the discussion. First, consider a single polygon. The basic rule for filling a polygon is as follows: If a point is inside the polygon, color it with the inside (fill) color. This conceptual algorithm indicates that polygon fill is a sorting problem, where we sort all the pixels in the frame buffer into those that are inside the polygon and those that are not. From this perspective, we obtain different polygon-fill algorithms using different ways of sorting the points. We introduce three possibilities:

- Flood fill
- Scanline fill
- Odd-even fill

![](img/35e619ad054ed9864569136343c33f02_361_0.png)

FIGURE 6.39 Polygon displayed by edges.

### 6.10.4 Flood Fill

We can display an unfilled polygon by rasterizing its edges into the frame buffer using Bresenham’s algorithm. Suppose that we have only two colors: a background color (white) and a foreground, or drawing, color (black). We can use the foreground color to rasterize the edges, resulting in a frame buffer colored as shown in Figure 6.39 for a simple polygon. If we can find an initial point (x, y) inside the polygon—a seed point—then we can look at its neighbors recursively, coloring them with the foreground color if they are not edge pixels. The flood-fill algorithm can be expressed in pseudocode, assuming that there is a function read_pixel that returns the color of a pixel:

```
flood_fill(int x, int y)
{
    if (read_pixel(x,y) == WHITE)
    {
        write_pixel(x,y,BLACK);
        flood_fill(x+1,y);
        flood_fill(x-1,y);
        flood_fill(x,y-1);
        flood_fill(x,y+1);
    }
}
```

![](img/35e619ad054ed9864569136343c33f02_361_1.png)

We can obtain a number of variants of flood fill by removing the recursion. One way to do so is to work one scanline at a time.

![](img/35e619ad054ed9864569136343c33f02_361_2.png)

### 6.10.5 Singularities

We can extend most polygon-fill algorithms to other shapes if we use care (see Exercise 6.17). Polygons have the distinct advantage that the locations of their edges are known exactly. Even polygons can present problems, however, when vertices lie on scanlines. Consider the two cases in Figure 6.40. If we are using an odd-even fill definition, we have to treat these two cases differently. For case (a), we can count the intersection of the scanline with the vertex as either zero or two edge crossings; for case (b), the vertex-scanline intersection must be counted as one edge crossing.

We can fix our algorithm in one of two ways. We can check to see which of the two situations we have and then count the edge crossings appropriately. Or we can prevent the special case of a vertex lying on an edge—a singularity—from ever arising. We rule it out by ensuring that no vertex has an integer y value. If we find one that does, we perturb its location slightly. Another method—one that is especially valuable if we are working in the frame buffer—is to consider a virtual frame buffer of twice the resolution of the real frame buffer. In the virtual frame buffer, pixels are located only at even values of y, and all vertices are located only at odd values of y. Placing pixel centers halfway between integers, as OpenGL does, is equivalent to using this approach.

## 6.11 HIDDEN-SURFACE REMOVAL

Although every fragment generated by rasterization corresponds to a location in a color buffer, we do not want to display the fragment by coloring the corresponding pixel if the fragment is from an object behind another opaque object. Hidden-surface removal (or visible-surface determination) is done to discover what part, if any, of each object in the view volume is visible to the viewer or is obscured from the viewer by other objects. We describe a number of techniques for a scene composed purely of planar polygons. Because most renderers will have subdivided surfaces into polygons at this point, this choice is appropriate. Line segments can be handled by slight modifications (see Exercise 6.7).

### 6.11.1 Object-Space and Image-Space Approaches

The study of hidden-surface-removal algorithms clearly illustrates the variety of available algorithms, the differences between working with objects and working with images, and the importance of evaluating the incremental effects of successive algorithms in the implementation process.

Consider a scene composed of k three-dimensional opaque flat polygons, each of which we can consider to be an individual object. We can derive a generic object-space approach by considering the objects pairwise, as seen from the center of projection. Consider two such polygons, A and B. There are four possibilities (Figure 6.41):

- 1. A completely obscures B from the camera; we display only A.
- 2. B obscures A; we display only B.
- 3. A and B both are completely visible; we display both A and B.
- 4. A and B partially obscure each other; we must calculate the visible parts of each polygon.

For complexity considerations, we can regard the determination of which case we have and any required calculation of the visible part of a polygon as a single operation. We proceed iteratively. We pick one of the k polygons and compare it pairwise
