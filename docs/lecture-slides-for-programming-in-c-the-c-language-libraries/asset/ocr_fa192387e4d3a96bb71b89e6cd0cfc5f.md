# Finding Delaunay Triangulations with Lawson LOP

+   - given any triangulation of set P of points, can compute Delaunay triangulation of P using Lawson LOP
+   - select optimality criterion as locally-Delaunay or preferred-directions locally-Delaunay condition
+   - when edge flipped, which edges can have their optimality affected?
+   - let e denote edge being flipped
+   - let q denote quadrilateral formed by union of two faces incident on e
+   - let e' denote edge obtained by applying edge flip to e
+   - edges that should be marked as suspect are all flippable edges belonging to q
+   - for example, if edge e' was produced by flipping edge e, would need to mark all edges drawn with thicker line (as shown below) as suspect

![](bbox=[0.26, 0.73, 0.8, 0.92])