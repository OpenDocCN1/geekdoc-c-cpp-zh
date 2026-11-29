![](bbox=[0.28, 0.08, 0.65, 0.2])

Figure 4-4 The CGAffineTransform structure holds an affine transformation matrix by defining six key values in its fields (left). After applying an affine transform, a view’s origin may no longer coincide with its frame’s origin (right).

A view’s center makes the transition from pre-transform to post-transform without incident. The value may change, especially after scaling, but the property remains meaningful, regardless of what transform has been applied. The center property always refers to the geometric center of the view’s frame in the parent’s coordinate system.

The frame is not so resilient. After rotation, a view’s origin may be completely decoupled from the view. Look at Figure 4-4 (right). It shows a rotated view on top of its original frame (the smaller of the two outlines) and the updated frame (the larger outline). The circles indicate the view’s origin before and after rotation.

After the transform is applied, the frame updates to the minimum bounding box that encloses the view. Its new origin (the top-left corner of the outside view) has essentially nothing to do with the updated view origin (the circle at the top-middle). iOS does not provide a way to retrieve that adjusted point.

Recipe 4-5 introduces several methods that perform the math for you. It establishes properties that return a transformed view’s corners: top left, top right, bottom left, and bottom right. These coordinates are defined in the parent view; if you want to add a new view on top of the top circle in Figure 4-4 (right), you place its center at theView.transformedTopLeft.

The recipe also offers the originalFrame method, which returns the inner (original) frame shown in Figure 4-4, even when a transform has been applied. It does so in a rather ham-fisted way, but it works.

# Testing for View Intersection

By reader request, Recipe 4-5 adds code to check whether two transformed views intersect. The code also works with views that have not been transformed so that you can use it with any two views, although it’s a bit pointless to do so. (You can use the `CGRectIntersectsRect()` function for simple untransformed frames.) This custom intersection method works best for views whose frames do not represent their underlying geometry, like the one shown in Figure 4-4.

The `intersectsView:` method applies an axis separation algorithm for convex polygons. For each edge of each view, it tests whether all the points in one view fall on one side of the edge and whether all the points of the other view fall on the other side. This test is based on the half plane function, which returns a value indicating whether a point is on the left or right side of an edge.