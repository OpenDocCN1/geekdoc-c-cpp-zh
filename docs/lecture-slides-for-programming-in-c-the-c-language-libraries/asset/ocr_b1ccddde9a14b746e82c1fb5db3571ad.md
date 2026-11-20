![](bbox=[0.11, 0.18, 0.88, 0.43])

+   - let a, b, and c be three consecutive vertices of polygon in counterclockwise (CCW) order
+   - polygon is strictly convex if and only if, for every choice of a,b,c, c is to left of directed line through ab (i.e., orient2d(a,b,c) > 0)
+   - polygon is convex if and only if, for every choice of a, b, and c, c is to left of or collinear with directed line through ab (i.e., orient2d(a,b,c) >= 0)