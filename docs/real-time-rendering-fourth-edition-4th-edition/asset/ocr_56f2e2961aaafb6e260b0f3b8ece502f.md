![](bbox=[0.25, 0.18, 0.76, 0.47])

Figure 22.25. The upper left images shows a frustum (blue) and a general bounding volume (green), where a point p relative to the object has been selected. By tracing the point p where the object moves on the outside (upper right) and on the inside (lower left) of the frustum, as close as possible to the frustum, the frustum/BV can be reformulated into testing the point p against an outer and an inner volume. This is shown on the lower right. If the point p is outside the orange volume, then the BV is outside the frustum. The BV intersects the frustum if p is inside the orange area, and the BV is fully inside the frustum if p is inside the violet area.

cussed in Section 19.4 can also noticeably improve testing against a bounding volume hierarchy, though, are less useful with a SIMD implementation [529].

First, we derive the plane equations of the frustum, since these are needed for these sorts of tests. Frustum/sphere intersection is presented next, followed by an explanation of frustum/box intersection.

# 22.14.1. Frustum Plane Extraction

To do view frustum culling, the plane equations for the six different sides of the frustum are needed. We present here a clever and fast way of deriving these. Assume that the view matrix is V and that the projection matrix is P. The composite transform is then M = PV. A point s (where sw = 1) is transformed into t as t = Ms. At this point, t may have tu != 1 due to, for example, perspective projection. Therefore, all components in t are divided by tu to obtain a point u with uw = 1. For points inside the view frustum, it holds that -1 <= ui <= 1, for i = x, y, z, i.e., the point u is inside