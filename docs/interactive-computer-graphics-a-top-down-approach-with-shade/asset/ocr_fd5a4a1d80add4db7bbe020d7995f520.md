that we consider filling each polygon with a constant color—a choice we make only to clarify the discussion. First, consider a single polygon. The basic rule for filling a polygon is as follows: If a point is inside the polygon, color it with the inside (fill) color. This conceptual algorithm indicates that polygon fill is a sorting problem, where we sort all the pixels in the frame buffer into those that are inside the polygon and those that are not. From this perspective, we obtain different polygon-fill algorithms using different ways of sorting the points. We introduce three possibilities:

+   - Flood fill
+   - Scanline fill
+   - Odd-even fill

![](bbox=[0.066, 0.233, 0.273, 0.413])

FIGURE 6.39 Polygon displayed by edges.

# 6.10.4 Flood Fill

We can display an unfilled polygon by rasterizing its edges into the frame buffer using Bresenham’s algorithm. Suppose that we have only two colors: a background color (white) and a foreground, or drawing, color (black). We can use the foreground color to rasterize the edges, resulting in a frame buffer colored as shown in Figure 6.39 for a simple polygon. If we can find an initial point (x, y) inside the polygon—a seed point—then we can look at its neighbors recursively, coloring them with the foreground color if they are not edge pixels. The flood-fill algorithm can be expressed in pseudocode, assuming that there is a function read_pixel that returns the color of a pixel:

```
flood_fill(int x, int y)
{
    if (read_pixel(x,y) == WHITE)
    {
        write_pixel(x,y,BLACK);
        flood_fill(x+1,y);
        flood_fill(x-1,y);
        flood_fill(x,y-1);
        flood_fill(x,y+1);
    }
}
```

![](bbox=[0.106, 0.643, 0.253, 0.713])

We can obtain a number of variants of flood fill by removing the recursion. One way to do so is to work one scanline at a time.

![](bbox=[0.106, 0.763, 0.253, 0.833])

# 6.10.5 Singularities

We can extend most polygon-fill algorithms to other shapes if we use care (see Exercise 6.17). Polygons have the distinct advantage that the locations of their edges are known exactly. Even polygons can present problems, however, when vertices lie on scanlines. Consider the two cases in Figure 6.40. If we are using an odd-even fill definition, we have to treat these two cases differently. For case (a), we can count the

FIGURE 6.40 Singularities. (a) Zero or two edge crossings. (b) One edge crossing.