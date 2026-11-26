![](bbox=[0.1, 0.1, 0.9, 0.31])

![](bbox=[0.1, 0.32, 0.9, 0.47])

where k = 0, ..., [r]. Here, [r] computes the ceiling of r, which is the closest integer toward +∞, and [r] computes the floor, which is the closest integer toward −∞. Then, the rightmost point is just “snapped” to the rightmost endpoint. As can be seen in the middle illustration in Figure 17.55, this pattern not in symmetric. This leads to problems, since an adjacent patch may generate the points in the other direction, and so give cracks between the surfaces. Moreton solves this by creating a symmetric pattern of points, as shown at the bottom of Figure 17.55. See also Figure 17.56 for an example.

![](bbox=[0.1, 0.66, 0.9, 0.93])