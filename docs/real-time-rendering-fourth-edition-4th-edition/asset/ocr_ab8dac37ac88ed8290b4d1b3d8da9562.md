Another approximating scheme uses the following subdivision rules:

```
\(\mathbf{P}_{2i}^{k+1} = \frac{3}{4} \mathbf{P}_i^k + \frac{1}{8} (\mathbf{P}_{i-1}^k + \mathbf{P}_{i+1}^k),\)
\(\mathbf{P}_{2i+1}^{k+1} = \frac{1}{2} (\mathbf{P}_i^k + \mathbf{P}_{i+1}^k). (17.60)\)
```

The first line updates the existing points, and the second computes the midpoint on the line segment between two neighboring points. This scheme generates a cubic B-spline curve (Section 17.1.6). Consult the SIGGRAPH course on subdivision [1977], the Killer B's book [111], Warren and Weimer's subdivision book [1847], or Farin's CAGD book [458] for more about these curves.

Given a point **p** and its neighboring points, it is possible to directly “push” that point to the limit curve, i.e., determine what the coordinates of **p** would be on \(P_\infty\). This is also possible for tangents. See, for example, Joy's online introduction to this topic [843].

Many of the concepts for subdivision curves also apply to subdivision surfaces, which are presented next.

# 17.5 Subdivision Surfaces

Subdivision surfaces are a powerful paradigm for defining smooth, continuous, crackless surfaces from meshes with arbitrary topology. As with all other surfaces in this chapter, subdivision surfaces also provide infinite level of detail. That is, you can generate as many triangles or polygons as you wish, and the original surface representation is compact. An example of a surface being subdivided is shown in Figure 17.41. Another advantage is that subdivision rules are simple and easily implemented. A disadvantage is that the analysis of surface continuity often is mathematically involved. However, this sort of analysis is often of interest only to those who wish to create new subdivision schemes, and is out of the scope of this book. For such details, consult Warren and Weimer's book [1847] and the SIGGRAPH course on subdivision [1977].

In general, the subdivision of surfaces (and curves) can be thought of as a two-phase process [915]. Starting with a polygonal mesh, called the control mesh or the control cage, the first phase called the refinement phase, creates new vertices and reconnects to create new, smaller triangles. The second, called the smoothing phase, typically computes new positions for some or all vertices in the mesh. This is illustrated in Figure 17.42. It is the details of these two phases that characterize a subdivision scheme. In the first phase, a polygon can be split in different ways, and in the second phase, the choice of subdivision rules give different characteristics such as the level of continuity, and whether the surface is approximating or interpolating, which are properties described in Section 17.4.

A subdivision scheme can be characterized by being stationary or non-stationary, by being uniform or nonuniform, and whether it is triangle-based or polygon-based. A stationary scheme uses the same subdivision rules at every subdivision step, while