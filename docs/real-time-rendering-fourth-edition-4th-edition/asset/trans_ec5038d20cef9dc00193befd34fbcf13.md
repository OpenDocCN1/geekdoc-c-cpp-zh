

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_772_0.png)

图 17.35：左侧：使用不同递增（从左到右）混合半径混合的球体对，地面由重复的圆角盒组成。右侧：三个球体混合在一起。

as spheres, ellipsoids, or whatever is available, and blend these smoothly. Each object can be seen as an atom, and after blending the molecule of the atoms is obtained. Blending can be done in many different ways. An often-used method [1189, 1450] to blend two distances, d1 and d2, with a blend radius, r, is

```
h = min (max(0.5 + 0.5(d2 − d1)/rv, 0.0), 1.0),
d = (1 − h)d2 + hd1 + rv h(1 − h),
(17.57)
```

where d is the blended distance. While this function only blends the shortest distances to two objects, the function can be used repeatedly to blend more objects (see the right part of Figure 17.35).

To visualize a set of implicit functions, the usual method used is ray marching [673]. Once you can ray-march through a scene, it is also possible to generate shadows, reflections, ambient occlusion, and other effects. Ray marching within a signed distance field is illustrated in Figure 17.36. At first point, p, on the ray, we evaluate the

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_772_1.png)

图 17.36：带符号距离场的光线行进。虚线圆表示从其圆心到最近表面的距离。位置可以沿光线前进到上一位置圆的边界。

shortest distance, d, to the scene. Since this indicates that there is a sphere around p of radius d with no other object being any closer, we can move the ray d units along the ray direction and so on until we reach the surface within some epsilon, or when a predefined ray-march steps have been met, in which case we can assume that the background is hit. Two excellent examples are shown in Figure 17.37.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_773_0.png)

图 17.37。雨林（左侧）和蜗牛（右侧）使用带符号距离函数和光线行进过程生成。树木是使用带过程噪声位移的椭球体生成的。（图像使用 Shadertoy 和 Íñigo Quílez 的程序生成。）

Every implicit surface can also be turned into a surface consisting of triangles. There are several algorithms available for performing this operation [67, 558]. One well-known example is the marching cubes algorithm, described in Section 13.10. Code for performing polygonalization using algorithms by Wyvill and Bloomenthal is available on the web [171], and de Araujo et al. [67] present a survey on recent techniques for polygonalization of implicit surfaces. Tatarchuk and Shopf [1744] describe a technique they call marching tetrahedra, in which the GPU can be used to find isosurfaces in a three-dimensional data set. Figure 3.13 on page 48 shows an example of isosurface extraction using the geometry shader. Xiao et al. [1936] present a fluid simulation system in which the GPU computes the locations of 100k particles and uses them to display the isosurface, all at interactive rates.

## 17.4 细分曲线

Subdivision techniques are used to create smooth curves and surfaces. One reason why they are used in modeling is that they bridge the gap between discrete surfaces (triangle meshes) and continuous surfaces (e.g., a collection of Bézier patches), and can therefore be used for level of detail techniques (Section 19.9). Here, we will first describe how subdivision curves work, and then discuss the more popular subdivision surface schemes.

Subdivision curves are best explained by an example that uses corner cutting. See Figure 17.38. The corners of the leftmost polygon are cut off, creating a new polygon

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_774_0.png)

图 17.38。Chaikin 细分方案的示例。初始控制多边形 $P_0$ 被细分一次为 $P_1$，然后再细分为 $P_2$。可以看到，每个多边形 $P_i$ 的角在细分过程中都被切掉。经过无限次细分后，得到极限曲线 $P_\infty$。这是一个逼近方案，因为曲线不经过初始点。

with twice as many vertices. Then the corners of this new polygon are cut off, and so on to infinity (or, more practically, until we cannot see any difference). The resulting curve, called the *limit curve*, is smooth since all corners are cut off. This process can also be thought of as a low-pass filter since all sharp corners (high frequency) are removed. This process is often written as $P_0 \rightarrow P_1 \rightarrow P_2 \cdots \rightarrow P_\infty$, where $P_0$ is the starting polygon, also called the *control polygon*, and $P_\infty$ is the limit curve.

This subdivision process can be done in many different ways, and each is characterized by a subdivision scheme. The one shown in Figure 17.38 is called Chaikin's scheme [246] and works as follows. Assume the $n$ vertices of a polygon are $P_0 = \{\mathbf{p}_0^0, \dots, \mathbf{p}_{n-1}^0\}$, where the superscript denotes the level of subdivision. Chaikin's scheme creates two new vertices between each subsequent pair of vertices, say $\mathbf{p}_i^k$ and $\mathbf{p}_{i+1}^k$, of the original polygon as

```
\(\mathbf{p}_{2i}^{k+1} = \frac{3}{4}\mathbf{p}_i^k + \frac{1}{4}\mathbf{p}_{i+1}^k \text{ and } \mathbf{p}_{2i+1}^{k+1} = \frac{1}{4}\mathbf{p}_i^k + \frac{3}{4}\mathbf{p}_{i+1}^k.\) (17.58)
```

As can be seen, the superscript changes from $k$ to $k+1$, which means that we go from one subdivision level to the next, i.e., $P_k \rightarrow P_{k+1}$. After such a subdivision step is performed, the original vertices are discarded and the new points are reconnected. This kind of behavior can be seen in Figure 17.38, where new points are created 1/4 away from the original vertices toward neighboring vertices. The beauty of subdivision schemes comes from the simplicity of rapidly generating smooth curves. However, you do not immediately have a parametric form of the curve as in Section 17.1, though it can be shown that Chaikin's algorithm generates a quadratic B-spline [111, 458, 777, 1847]. So far, the presented scheme works for (closed) polygons, but most schemes can be extended to work for open polylines as well. In the case of Chaikin, the only difference is that the two endpoints of the polyline are kept in each subdivision step (instead of being discarded). This makes the curve go through the endpoints.

There are two different classes of subdivision schemes, namely *approximating* and *interpolating*. Chaikin's scheme is approximating, as the limit curve, in general, does

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_775_0.png)

图 17.39。4 点细分方案的示例。这是一个插值方案，因为曲线经过初始点，并且通常曲线 \(P_{i+1}\) 经过 \(P_i\) 的点。请注意，图 17.38 中使用了相同的控制多边形。

not lie on the vertices of the initial polygon. This is because the vertices are discarded (or updated, for some schemes). In contrast, an interpolating scheme keeps all the points from the previous subdivision step, and so the limit curve \(P_\infty\) goes through all the points of \(P_0, P_1, P_2\), and so on. This means that the scheme interpolates the initial polygon. An example, using the same polygon as in Figure 17.38, is shown in Figure 17.39. This scheme uses the four nearest points to create a new point [402]:

```
\(\mathbf{p}_{2i}^{k+1} = \mathbf{p}_i^k,\)
\(\mathbf{p}_{2i+1}^{k+1} = (\frac{1}{2} + w)(\mathbf{p}_i^k + \mathbf{p}_{i+1}^k) - w(\mathbf{p}_{i-1}^k + \mathbf{p}_{i+2}^k).\) (17.59)
```

The first line in Equation 17.59 simply means that we keep the points from the previous step without changing them (i.e., interpolating), and the second line is for creating a new point in between \(\mathbf{p}_i^k\) and \(\mathbf{p}_{i+1}^k\). The weight \(w\) is called a _tension parameter_. When \(w=0\), linear interpolation is the result, but when \(w=1/16\), we get the kind of behavior shown in Figure 17.39. It can be shown [402] that the resulting curve is \(C^1\) when \(0 < w < 1/8\). For open polylines we run into problems at the endpoints because we need two points on both sides of the new point, and we only have one. This can be solved if the point next to the endpoint is reflected across the endpoint. So, for the start of the polyline, \(\mathbf{p}_1\) is reflected across \(\mathbf{p}_0\) to obtain \(\mathbf{p}_{-1}\). This point is then used in the subdivision process. The creation of \(\mathbf{p}_{-1}\) is shown in Figure 17.40.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_775_1.png)

图 17.40。为开放折线创建反射点 \(\mathbf{p}_{-1}\)。反射点计算如下：\(\mathbf{p}_{-1} = \mathbf{p}_0 - (\mathbf{p}_1 - \mathbf{p}_0) = 2\mathbf{p}_0 - \mathbf{p}_1\)。

