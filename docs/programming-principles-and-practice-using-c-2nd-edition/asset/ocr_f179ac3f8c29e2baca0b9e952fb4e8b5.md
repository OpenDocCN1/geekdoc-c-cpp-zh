Obviously, this creates a Polygon that (to the last pixel) is identical to our original Closed_polyline:

![](bbox=[0.17, 0.14, 0.78, 0.46])

Ensuring that a Polygon really represents a polygon turned out to be surprisingly messy: The check for intersection that we left out of Polygon::add() is arguably the most complicated in the whole graphics library. If you are interested in fiddly coordinate manipulation of geometry, have a look at the code.

The trouble is that Polygon's invariant “the points represent a polygon” can't be verified until all points have been defined; that is, we are not – as strongly recommended – establishing Polygon's invariant in its constructor. We considered removing add() and requiring that a Polygon be completely specified by an initializer list with at least three points, but that would have complicated uses where a program generated a sequence of points.

# 13.9 Rectangle

The most common shape on a screen is a rectangle. The reasons for that are partly cultural (most of our doors, windows, pictures, walls, bookcases, pages, etc. are also rectangular) and partly technical (keeping a coordinate within rectangular space is simpler than for any other shaped space). Anyway, rectangles are