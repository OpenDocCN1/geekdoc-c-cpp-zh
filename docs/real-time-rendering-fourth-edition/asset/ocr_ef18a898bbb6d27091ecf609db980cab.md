![](bbox=[0.335, 0.102, 0.625, 0.292])

Figure 23.4. Guard-bands to attempt to avoid full clipping. Assume that the guard-band region is \(\pm 16\)K pixels in both \(x\) and \(y\). The screen in the middle is then approximately \(6500 \times 4900\) pixels, which indicates that these triangles are huge. The two green triangles at the bottom are called either as part of triangle setup or in previous steps. The common case is the blue triangle in the middle which does not need clipping because it is fully inside the guard band and, hence, since just the visible tiles are processed. The red triangles are outside the guard band and intersect the screen area, and so these need clipping. Note that the red triangle to the right is clipped into two triangles.

gles. For the edges of the screen, most GPUs then use *guard-band clipping*, a simpler scheme that avoids the more complex full clip process. The algorithm is visualized in Figure 23.4.

# 23.1.1 Interpolation

In Section 28.2.1, barycentric coordinates were generated as a byproduct of computing the intersection of a ray and a triangle. Any per-vertex attribute, \(a_i, i \in \{0, 1, 2\}\), can be interpolated using the barycentric coordinates \((u, v)\) as

```
\(a(u, v) = (1 - u - v)a_0 + ua_1 + va_2,\) (23.4)
```

where \(a(u, v)\) is the interpolated attribute at \((u, v)\) over the triangle. The definitions of the barycentric coordinates are

```
\(u = \frac{A_1}{A_0 + A_1 + A_2}, \quad v = \frac{A_2}{A_0 + A_1 + A_2},\) (23.5)
```

where \(A_i\) are the areas of the subtriangles shown on the left in Figure 23.5. The third coordinate \(w = A_0/(A_0 + A_1 + A_2)\) is part of the definition as well, which shows that \(u + v + w = 1\), i.e., \(w = 1 - u - v\). We use the term \(1 - u - v\) here instead of \(w\).

The edge equation in Equation 23.2 can be expressed as the normal of the edge. \(\mathbf{n}_2 = (a_2, b_2)\), as

```
\(e_2(x, y) = e_2(\mathbf{p}) = \mathbf{n}_2 \cdot ((x, y) - \mathbf{p}_0) = \mathbf{n}_2 \cdot (\mathbf{p} - \mathbf{p}_0),\) (23.6)
```