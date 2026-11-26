![](bbox=[0.29, 0.19, 0.65, 0.34])

Figure 23.1. A triangle, with three two-dimensional vertices p0, p1, and p2 in screen space. The size of the screen is 16 x 8 pixels. Notice that the center of a pixel (x, y) is (x + 0.5, y + 0.5). The normal vector (scaled in length by 0.25) for the bottom edge is shown in red. Only the green pixels are inside the triangle. Helper pixels, in yellow, belong to quads (2 x 2 pixels) where at least one pixel is considered inside, and where the helper pixel's sample point (center) is outside the triangle. Helper pixels are needed to compute derivatives using finite differences.

be seen, the pixel grid is divided into groups of 2 x 2 pixels, called quads. To be able to compute derivatives, which are needed for texture level of detail (Section 23.8), pixel shading is computed for all quads where at least one pixel is inside the triangle (also discussed in Section 3.8). This is a central design of most, if not all, GPUs and influences many of the following stages. The smaller the triangle, the greater the ratio of helper pixels to pixels inside the triangle. This relationship means that small triangles are expensive (in proportion to triangle area) when performing pixel shading. The worst scenario is a triangle covering a single pixel, which means that it needs three helper pixels. The number of helper pixels is sometimes referred to as quad overshading.

To determine whether a pixel center, or any other sample position, is inside a triangle, the hardware uses an edge function for each triangle edge [1417]. These are based on line equations, i.e.,

```
n . ((x, y) - p) = 0, (23.1)
```

where n is a vector, sometimes called the normal of the edge, which is orthogonal to the edge, and p is a point on the line. Such equations can be rewritten as ax + by + c = 0. Next, we will derive the edge function e2(x, y) through p0 and p1. The edge vector is p1 - p0, and so the normal is that edge rotated 90 degrees counterclockwise, i.e., n2 = (-(p1y - p0y), p1x - p0x), which points to the inside of the triangle, as shown in Figure 23.1. By inserting n2 and p0 into Equation 23.1, e2(x, y) becomes

```
e2(x, y) = -(p1y - p0y)(x - p0x) + (p1x - p0x)(y - p0y)
= -(p1y - p0y)x + (p1x - p0x)y + (p1y - p0y)p0x - (p1x - p0x)p0y
= a2x + b2y + c2. (23.2)
```