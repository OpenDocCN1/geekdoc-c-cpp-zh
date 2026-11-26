![](bbox=[0.18, 0.1, 0.84, 0.52])

Figure 16.9. In the top row, the underlying mesh of a surface shows a shading discontinuity. Vertex b is a T-vertex, as it belongs to the triangles to the left of it, but it is not a part of the triangle adc. One solution is to add this T-vertex to this triangle and create triangles abd and bed (not shown). Long and thin triangles are more likely to cause other shading problems, as retriangulating is often a better solution, shown in the bottom row.

angle, so point b is a T-vertex. Lengyel [1023] discusses how to find such vertices and provides code to properly retriangulate convex polygons. Cignoni et al. [267] describe a method to avoid creating degenerate (zero-area) triangles when the T-vertices' locations are known. Their algorithm is O(n) and is guaranteed to produce at most one triangle strip and fan.

# 16.3 Consolidation

Once a model has passed through any tessellation algorithms needed, we are left with a set of polygons representing the model. There are a few operations that may be useful for displaying these data. The simplest is checking whether the polygon itself is properly formed, that it has at least three unique vertex locations, and that they are not collinear. For example, if two vertices in a triangle match, then it has no area