

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_792_0.png)

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_792_1.png)

其中 k = 0, ..., ⌈r⌉。这里，⌈r⌉ 计算 r 的上取整，即向 +∞ 方向最近的整数，而 ⌊r⌋ 计算下取整，即向 −∞ 方向最近的整数。然后，最右端点会被“捕捉”到最右端点。如图 17.55 中间的插图所示，此模式不对称。这会导致问题，因为相邻补片可能会向相反方向生成点，从而在表面之间产生裂缝。Moreton 通过创建对称点模式来解决此问题，如图 17.55 底部所示。另请参见图 17.56 了解示例。

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_792_2.png)

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_793_0.png)

到目前为止，我们已了解用于在矩形域上细分曲面的方法，例如 Bézier 补片。然而，三角形也可以使用分数进行细分 [1745]，如图 17.57 所示。与四边形一样，也可以为每个三角形边指定独立的分数细分率。如前所述，这使自适应细分（第 17.6.2 节）成为可能，如图 17.58 所示，其中渲染了位移映射地形。一旦创建了三角形或四边形，它们就可以转发到管道中的下一步，该步骤将在下一小节中讨论。

## 17.6.2 自适应细分

如果采样率足够高，均匀细分效果良好。然而，曲面上的某些区域可能不需要像其他区域那样进行高细分。这可能是因为曲面在某些区域弯曲更快，因此可能需要在那里进行更高的细分，而曲面的其他部分几乎是平坦的或很远，只需要少量三角形来近似它们。解决生成不必要三角形问题的方法是 *自适应细分*，它是指根据某些度量（例如

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_793_1.png)

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_794_0.png)

图 17.59。左侧，两个区域之间可见裂缝。这是因为右侧的细分率高于左侧。问题在于右侧区域在黑圈处对曲面进行了求值，而左侧区域没有。标准解决方案显示在右侧。

curvature, triangle edge length, or some screen size measure). Figure 17.58 shows an example of adaptive tessellation for terrain.

Care must be taken to avoid cracks that can appear between different tessellated regions. See Figure 17.59. When using fractional tessellation, it is common to base the edge tessellation factors on information that comes from only the edge itself, since the edge data are all that is shared between the two connected patches. This is a good start, but due to floating point inaccuracies, there can still be cracks. Neißner et al. [1279] discuss how to make the computations fully watertight, e.g., by making sure that, for an edge, the exact same point is returned regardless of whether tessellation is done from p0 to p1, or vice versa.

In this section, we will present some general techniques that can be used to compute fractional tessellation rates, or to decide when to terminate further tessellation and when to split larger patches into a set of smaller ones.

### Terminating Adaptive Tessellation

To provide adaptive tessellation, we need to determine when to stop the tessellation, or equivalently how to compute fractional tessellation factors. Either you can use only the information of an edge to determine if tessellation should be terminated, or use information from an entire triangle, or a combination.

It should also be noted that with adaptive tessellation, one can get swimming or popping artifacts from frame to frame if the tessellation factors for a certain edge change too much from one frame to the next. This may be a factor to take into consideration when computing tessellation factors as well. Given an edge, (a, b), with an associated curve, i.e., a patch edge curve, we can try to estimate how flat the curve is between a and b. See Figure 17.60. The midpoint in parametric space between a and b is found, and its three-dimensional counterpart, c, is computed. Finally, the length, l, between c and its projection, d, onto the line between a and b, is computed. This length, l, is used to determine whether the curve segment on that edge is flat enough. If l is small enough, it is considered flat. Note that this method may falsely consider an S-shaped curve segment to be flat. A solution to this is to randomly perturb the parametric sample point [370]. An alternative to using just l is to use

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_795_0.png)

Figure 17.60. The points a and b have already been generated on this surface. The question is: Should a new point, that is c, be generated on the surface?

the ratio $l/||\mathbf{a} - \mathbf{b}||$, giving a relative measure [40]. Note that this technique can be extended to consider a triangle as well, where you simply compute the surface point in the middle of the triangle and use the distance from that point to the triangle's plane. To be certain that this type of algorithm terminates, it is common to set some upper limit on how many subdivisions can be made. When that limit is reached, the subdivision ends. For fractional tessellation, the vector from **c** to **d** can be projected onto the screen, and its (scaled) length used as a tessellation rate.

So far we have discussed how to determine the tessellation rate from only the shape of the surface. Other factors that typically are used for on-the-fly tessellation include whether the local neighborhood of a vertex is [769, 1935]:

- Inside the view frustum.
- Frontfacing.
- Occupying a large area in screen space.
- Close to the silhouette of the object.

These factors will be discussed in turn here. For view frustum culling, one can place a sphere to enclose the edge. This sphere is then tested against the view frustum. If it is outside, we do not subdivide that edge further.

For face culling, the normals at **a**, **b**, and possibly **c** can be computed from the surface description. These normals, together with **a**, **b**, and **c**, define three planes. If all are backfacing, it is likely that no further subdivision is needed for that edge.

There are many different ways to implement screen-space coverage (see also Section 19.9.2). All methods project some simple object onto the screen and estimate the length or area in screen space. A large area or length implies that tessellation should proceed. A fast estimation of the screen-space projection of a line segment from **a** to **b** is shown in Figure 17.61. First, the line segment is translated so that its midpoint is on the view ray. Then, the line segment is assumed to be parallel to the near plane, **n**, and the screen-space projection, $s$, is computed from this line segment. Using the points of the line segment $\mathbf{a}'$ and $\mathbf{b}'$ to the right in the illustration, the screen-space projection is then

```
$s = \frac{\sqrt{(\mathbf{a}' - \mathbf{b}') \cdot (\mathbf{a}' - \mathbf{b}')}}{\mathbf{v} \cdot (\mathbf{a}' - \mathbf{e})}.$ (17.71)
```

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_796_0.png)

Figure 17.61. Estimation of the screen-space projection, s, of the line segment.

The numerator is simply the length of the line segment. This is divided by the distance from the eye, e, to the line segment's midpoint. The computed screen-space projection, s, is then compared to a threshold, t, representing the maximum edge length in screen space. Rewriting the previous equation to avoid computing the square root, if the following condition is true, the tessellation should continue:

```
$$ s > t \Longleftrightarrow (\mathbf{a}' - \mathbf{b}') \cdot (\mathbf{a}' - \mathbf{b}') > t^2 (\mathbf{v} \cdot (\mathbf{a}' - \mathbf{e}))^2. \quad (17.72) $$
```

Note that t^2 is a constant and so can be precomputed. For fractional tessellation, s from Equation 17.71 can be used as the tessellation rate, possibly with a scaling factor applied. Another way to measure projected edge length is to place a sphere at the center of the edge, make the radius half the edge length, and then use the projection of the sphere as the edge tessellation factor [1288]. This test is proportional to the area, while the test just presented is proportional to edge length.

A more accurate tessellation rate for the silhouette edge is important, since they play a prime role for the perceived quality of the object. Finding if a triangle is near a silhouette edge can be done by testing whether the dot product between the normal at a and the vector from the eye to a is close to zero. If this is true for any of a, b, or c, further tessellation should be done.

For displaced subdivision, Nießner and Loop [1281] use one of the following factors for each base mesh vertex, v, which is connected to n edge vectors e_i, i in {0, 1, ..., n-1}:

```
$$ \begin{aligned} f_1 &= k_1 \cdot |\mathbf{e} - \mathbf{v}|, \\ f_2 &= k_2 \sqrt{\sum \mathbf{e}_i \times \mathbf{e}_{i+1}}, \\ f_3 &= k_3 \max(|\mathbf{e}_0|, |\mathbf{e}_1|, \dots, |\mathbf{e}_{n-1}|), \end{aligned} \quad (17.73) $$
```

where the loop index, i, goes over all n edges e_i connected to v, c is the position of the camera, and k_i are user-supplied constants. Here, f_1 is simply based on the distance to the vertex from the camera, f_2 computes the area of the quads connected to v, and f_3 uses the largest edge length. The tessellation factor for a vertex is

