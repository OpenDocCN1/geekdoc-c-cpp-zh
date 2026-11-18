each location in the z-buffer contains the distance along the ray corresponding to the location of the closest intersection point on any polygon found so far.

The calculation proceeds as follows. We rasterize, polygon by polygon, using one of the methods from Section 6.10. For each fragment on the polygon corresponding to the intersection of the polygon with a ray through a pixel, we compute the depth from the center of projection. We compare this depth to the value in the z-buffer corresponding to this fragment. If this depth is greater than the depth in the z-buffer, then we have already processed a polygon with a corresponding fragment closer to the viewer, and this fragment is not visible. If the depth is less than the depth in the z-buffer, then we have found a fragment closer to the viewer. We update the depth in the z-buffer and place the shade computed for this fragment at the corresponding location in the color buffer. Note that for perspective views, the depth we are using in the z-buffer algorithm is the distance that has been altered by the normalization transformation that we discussed in Chapter 4. Although this transformation is nonlinear, it preserves relative distances. However, this nonlinearity can introduce numerical inaccuracies, especially when the distance to the near clipping plane is small.

Unlike other aspects of rendering where the particular implementation algorithms may be unknown to the user, for hidden-surface removal, OpenGL uses the z-buffer algorithm. This exception arises because the application program must initialize the z-buffer explicitly every time a new image is to be generated.

The z-buffer algorithm works well with image-oriented approaches to implementation because the amount of incremental work is small. Suppose that we are rasterizing a polygon, scanline by scanline—an option we examined in Section 6.9. The polygon is part of a plane (Figure 6.50) that can be represented as

```
ax + by + cz + d = 0.
```

Suppose that \((x_1, y_1, z_1)\) and \((x_2, y_2, z_2)\) are two points on the polygon (and the plane). If

```
\Delta x = x_2 - x_1,
\Delta y = y_2 - y_1,
\Delta z = z_2 - z_1,
```

then the equation for the plane can be written in differential form as

```
a\Delta x + b\Delta y + c\Delta z = 0.
```