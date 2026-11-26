![](bbox=[0.21, 0.1, 0.74, 0.3])

Figure 23.1. A triangle, with two-dimensional vertices \(\mathbf{p}_0\), \(\mathbf{p}_1\), and \(\mathbf{p}_2\) in screen space. The size of the screen is \(16 \times 8\) pixels. Notice that the center of a pixel \((x, y)\) is \((x + 0.5, y + 0.5)\). The normal vector (scaled in length by 0.25) for the bottom edge is shown in red. Only the green pixels are inside the triangle. Helper pixels (shown as gray squares (\(2 \times 2\) pixels) where at least one pixel is contained inside the triangle and where the helper pixel's bounding box is outside the triangle). Helper pixels are needed to compute derivatives using finite differences.

be seen, the pixel grid is divided into groups of \(2 \times 2\) pixels, called quads. To be able to compute derivatives, which are needed for texture level of detail (Section 23.8), pixel shading is computed for all quads where at least one pixel is inside the triangle (also discussed in Section 3.8). This is a central design of most, if not all, GPUs and influences many of the following stages. The smaller the triangle, the greater the ratio of helper pixels to pixels inside the triangle. This relationship means that small triangles are expensive (in proportion to triangle area) when performing pixel shading. The worst scenario is a triangle covering a single pixel, which means that it needs three helper pixels. The number of helper pixels is sometimes referred to as quad overshading.

To determine whether a pixel center, or any other sample position, is inside a triangle, the hardware uses an edge function for each triangle edge [1417]. These are based on line equations, i.e.,

\(\mathbf{n} \cdot ((x, y) - \mathbf{p}) = 0, \quad (23.1)\)

where \(\mathbf{n}\) is a vector, sometimes called the normal of the edge, which is orthogonal to the edge, and \(\mathbf{p}\) is a point on the line. Such equations can be rewritten as \(ax + by + c = 0\). Next, we will derive the edge function \(e_2(x, y)\) through \(\mathbf{p}_0\) and \(\mathbf{p}_1\). The edge vector is \(\mathbf{p}_1 - \mathbf{p}_0\), and so the normal is that edge rotated 90 degrees counterclockwise, i.e., \(\mathbf{n}_2 = (-(p_{1y} - p_{0y}), p_{1x} - p_{0x})\), which points to the inside of the triangle, as shown in Figure 23.1. By inserting \(\mathbf{n}_2\) and \(\mathbf{p}_0\) into Equation 23.1, \(e_2(x, y)\) becomes

\(e_2(x, y) = -(p_{1y} - p_{0y})(x - p_{0x}) + (p_{1x} - p_{0x})(y - p_{0y})\)
\(= -(p_{1y} - p_{0y})x + (p_{1x} - p_{0x})y + (p_{1y} - p_{0y})p_{0x} - (p_{1x} - p_{0x})p_{0y}\)
\(= a_2x + b_2y + c_2. \quad (23.2)\)