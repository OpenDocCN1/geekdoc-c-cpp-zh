![](bbox=[0.078, 0.122, 0.32, 0.29])

FIGURE 6.54 The z-extents of sorted polygons.

![](bbox=[0.06, 0.37, 0.5, 0.49])

FIGURE 6.55 Test for overlap in x- and y-extents. (a) Nonoverlapping x-extents. (b) Nonoverlapping y-extents.

the other polygons and can be painted first. However, the others cannot be painted based solely on the z-extents.

If the z-extents of two polygons overlap, we still may be able to find an order to paint (render) the polygons individually and yield the correct image. The depth-sort algorithm runs a number of increasingly more difficult tests, attempting to find such an ordering. Consider a pair of polygons whose z-extents overlap. The simplest test is to check their x- and y-extents (Figure 6.55). If either of the x- or y-extents do not overlap, neither polygon can obscure the other and they can be painted in either order. Even if these tests fail, it may still be possible to find an order in which we can paint the polygons individually. Figure 6.56 shows such a case. All the vertices of one polygon lie on the same side of the plane determined by the other. We can process the vertices (see Exercise 6.12) of the two polygons to determine whether this case exists.

![](bbox=[0.72, 0.61, 0.93, 0.74])

FIGURE 6.56 Polygons with overlapping extents.

8. The x- and y-extent tests apply to only a parallel view. Here is another example of the advantage of working in normalized device coordinates after perspective normalization.