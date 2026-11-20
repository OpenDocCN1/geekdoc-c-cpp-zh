# # Edge Flips

+   - edge e in triangulation said to be flippable if e has two incident faces (i.e., is not on triangulation boundary) and union of these two faces is strictly convex quadrilateral q.

+   - if e is flippable, valid triangulation obtained if e deleted from triangulation and replaced by other diagonal e' of quadrilateral q

+   - such transformation known as edge flip

+   - edge-flip example:

![](bbox=[0.25, 0.5, 0.75, 0.7])

+   - number of different triangulations of n vertices upper bounded by \(\binom{n}{2} = \frac{n^2-n}{2}\), which is \(O(n^2)\)

+   - all triangulations of set of vertices have same number of edges

+   - every triangulation reachable from every other triangulation by edge flips