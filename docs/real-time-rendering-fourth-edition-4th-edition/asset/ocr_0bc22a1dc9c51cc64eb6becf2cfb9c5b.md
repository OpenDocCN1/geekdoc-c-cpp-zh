$f_i$-functions can be multiplied by $w_0 w_1 w_2$; e.g., we store $w_1 w_2 f_0(x, y)$, $w_0 w_2 f_1(x, y)$, and $w_0 w_1 f_2(x, y)$ [1159]. The perspective-correct barycentric coordinates are

\((\bar{u}(x, y), \bar{v}(x, y)) = \frac{(f_1(x, y), f_2(x, y))}{f_0(x, y) + f_1(x, y) + f_2(x, y)},\) (23.11)

which need to be computed once per pixel and can then be used to interpolate any attribute with correct perspective foreshortening. Note that these coordinates are not proportional to the areas of the subtriangles as is the case for $(u, v)$. In addition, the denominator is not constant, as is the case for barycentric coordinates, which is the reason why this division must be performed per pixel.

Finally, note that since depth is $z/w$, we can see in Equation 23.10 that we should not use those equations since they already are divided by $w$. Hence, $z_i/w_i$ should be computed per vertex, and then linearly interpolated using $(u, v)$. This has several advantages, e.g., for compression of depth buffers (Section 23.7).

# 23.1.2 Conservative Rasterization

From DirectX 11 and through using extensions in OpenGL, a new type of triangle traversal called _conservative rasterization_ (CR) is available. CR comes in two types called overestimated CR (OCR) and underestimated CR (UCR). Sometimes they are also called outer-conservative rasterization and inner-conservative rasterization. These are illustrated in Figure 23.7.

Loosely speaking, all pixels that overlap or are inside a triangle are visited with OCR and only pixels that are fully inside the triangle are visited with UCR. Both OCR and UCR can be implemented using tiled traversal by shrinking the tile size to one pixel [24]. When no support is available in hardware, one can implement OCR using the geometry shader or using triangle expansion [676]. For more information about CR, we refer to the specifications of the respective API. CR can be useful for collision detection in image space, occlusion culling, shadow computations [1930], and antialiasing, among other algorithms.

![](bbox=[0.383, 0.665, 0.656, 0.773])

**Figure 23.7.** Conservative rasterization of a triangle. All colored pixels belong to the triangle when using outer-conservative rasterization. The yellow and green pixels are inside the triangle using standard rasterization, and only the green pixels are generated using inner-conservative rasterization.