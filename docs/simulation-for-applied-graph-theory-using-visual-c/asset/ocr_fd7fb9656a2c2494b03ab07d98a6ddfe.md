which is the incremental insertion algorithm for Delaunay triangulation, decides the insertion of nodes one at a time.

# 7.3.2 Delaunay's Gift Wrapping Algorithm

The gift wrapping algorithm for Delaunay triangulation forms a triangle by adjoining specified edges following a very simple procedure. It start with an oriented edge, let us say e = v1v2 where v1 and v2 are two nodes. During the execution of the algorithm, a circumcircle that contains only e and no other points will be formed. The circumcircle will keep on deforming by expanding in front of e and at the same time shrinking behind e in order to find the node by which to construct a triangle in front of the oriented edge. During the execution of the gift wrapping procedure, the specified oriented edge is classified as unfinished if a triangle in front of the edge is not yet identified. The oriented edge will only be classified as finished once the triangle in front of the edge is constructed or there is no way to construct a triangle since the oriented edge itself is a boundary edge. Figure 7.12 shows the execution of the gift wrapping algorithm to construct a Delaunay triangulation. Note that as the circumcircle keeps on deforming in order to find the node, the center of all the circumcircles lies on the bisector of the oriented edge.

```
The algorithm of gift wrapping can be summarized as follows:
Given: Set V = {vi} for i = 1, 2,..n of all points in a two-dimensional domain
Problem: To find Delaunay triangulation
Initialization:
Construct e = v1v2/e is oriented edge;
Construct circumcircle containing e;
Compute bisector of e;
Process:
While (e is unfinished)
For k = 1 to n
Deformed circumcircle until it touches any available node, vi, in front of e;
A triangle vivjvk will be constructed and the current e will be identified as finished;
Endwhile
Output: A set of Delaunay triangulation, T.
```

![](bbox=[0.15, 0.67, 0.85, 0.89])