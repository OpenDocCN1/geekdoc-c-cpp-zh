
## 17.2.4 PN Triangles

Given an input triangle mesh with normals at each vertex, the goal of the PN triangle scheme by Vlachos et al. [1819] is to construct a better-looking surface compared to using just triangles. The letters “PN” are short for “point and normal,” since that is all the data you need to generate the surfaces. They are also called N-patches. This scheme attempts to improve the triangle mesh’s shading and silhouettes by creating a curved surface to replace each triangle. Tessellation hardware is able to make each surface on the fly because the tessellation is generated from each triangle’s points and normals, with no neighbor information needed. See Figure 17.27 for an example. The algorithm presented here builds upon work by van Overveld and Wyvill [341].

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_764_0.png)

Figure 17.27. The columns show different levels of detail of the same model. The original triangle data, consisting of 414 triangles, is shown on the left. The middle model has 3,726 triangles, while the right has 20,286 triangles, all generated with the presented algorithm. Note how the silhouette and the shading improve. The bottom row shows the models in wireframe, which reveals that each original triangle generates the same amount of subtriangles. (Model courtesy of 4t Software. Images from ATI Technologies Inc. demo.)

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_765_0.png)

Figure 17.28. How the Bézier point p210 is computed using the normal n200 at p300, and the two corner points p300 and p030.

Assume that we have a triangle with vertices p300, p030, and p003 with normals n200, n020, and n002. The basic idea is to use this information to create a cubic Bézier triangle for each original triangle, and to generate as many triangles as we wish from the Bézier triangle.

To shorten notation, w = 1 - u - v will be used. A cubic Bézier triangle is given by

```
p(u, v) = \sum_{i+j+k=3} B_{ijk}^3(u, v) p_{ijk}
= u^3 p_{300} + v^3 p_{030} + w^3 p_{003} + 3u^2 v p_{210} + 3u^2 w p_{201}
+ 3v^2 u p_{120} + 3v^2 w p_{021} + 3v w^2 p_{012} + 3u w^2 p_{102} + 6uvw p_{111}.
```

See Figure 17.22. To ensure C^0 continuity at the borders between two PN triangles, the control points on the edge can be determined from the corner control points and the normals at those corners. (assuming that normals are shared between adjacent triangles).

Say that we want to compute p210 using the control points p300, p030 and the normal n200 at p300, as illustrated in Figure 17.28. Simply take the point 2/3 p300 + 1/3 p030 and project it in the direction of the normal, n200, onto the tangent plane defined by p300 and n200 [457, 458, 1819]. Assuming normalized normals, the point p210 is computed as

```
p_{210} = \frac{1}{3} (2p_{300} + p_{030} - (n_{200} \cdot (p_{300} - p_{003})) n_{200}).
```

The other border control points can be computed similarly, so it only remains to compute the interior control point, p111. This is done as shown in the next equation, and this choice follows a quadratic polynomial [457, 458]:

```
p_{111} = \frac{1}{4} (p_{210} + p_{120} + p_{102} + p_{201} + p_{021} + p_{012}) - \frac{1}{6} (p_{300} + p_{030} + p_{003}).
```

Instead of using Equation 17.42 to compute the two tangents on the surface, and subsequently the normal, Vlachos et al. [1819] choose to interpolate the normal using a quadratic scheme, as shown here:

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_766_0.png)

Figure 17.29. This figure illustrates why quadratic interpolation of normals is needed, and why linear interpolation is not sufficient. The left column shows what happens when linear interpolation of normals is used. This works fine when the normals describe a convex surface (top), but breaks down when the surface has an inflection (bottom). The right column illustrates quadratic interpolation. (Illustration after van Overveld and Wyvill [1342].)

```
n(u, v) = \sum_{i+j+k=2} B_{ijk}^2(u, v) n_{ijk}
= u^2 n_{200} + v^2 n_{020} + w^2 n_{002} + 2(uv n_{110} + uw n_{101} + vw n_{011}). (17.46)
```

This can be thought of as a Bézier triangle of degree two, where the control points are six different normals. In Equation 17.46, the choice of the degree, i.e., quadratic, is quite natural, since the derivatives are of one degree lower than the actual Bézier triangle, and because linear interpolation of the normals cannot describe an inflection. See Figure 17.29.

To be able to use Equation 17.46, the normal control points n110, n101, and n011 need to be computed. One intuitive, but flawed, solution is to use the average of n200 and n020 (normals at the vertices of the original triangle) to compute n110. However, when n200 = n020, then the problem shown at the lower left in Figure 17.29 will occur again as encountered. Instead, n110 is constructed by first taking the average of n200 and n020, and then reflecting this normal in the plane π, which is shown in Figure 17.30. This plane has a normal parallel to the difference between the endpoints p300 and p030. Since only normal vectors will be reflected in π, we can assume that π passes through the origin. Also, note that each normal should be normalized. Mathematically, the unnormalized version of n110 is expressed as [819]

```
n'_{110} = n_{200} + n_{020} - 2 \frac{(p_{030} - p_{300}) \cdot (n_{200} + n_{020})}{(p_{030} - p_{300}) \cdot (p_{030} - p_{300})} (p_{300} - p_{003}). (17.47)
```

Originally, van Overveld and Wyvill used a factor of 3/2 instead of the 2 in this equation. Which value is best is hard to judge from looking at images, but using 2 gives the nice interpretation of a true reflection in the plane.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_767_0.png)

Figure 17.30. Construction of n110 for PN triangles. The dashed normal is the average of n200 and n020, and n110 is this normal reflected in the plane π. The plane π has a normal that is parallel to p030 - p300.

At this point, all Bézier points of the cubic Bézier triangle and all the normal vectors for quadratic interpolation have been computed. It only remains to create triangles on the Bézier triangle so that they can be rendered. Advantages of this approach are that the surface gets a better silhouette and shape for relatively lower cost.

One way to specify levels of detail is the following. The original triangle data are considered LOD 0. The LOD number then increases with the number of newly introduced vertices on a triangle edge. So, LOD 1 introduces one new vertex per edge, and so creates four subtriangles on the Bézier triangle, and LOD 2 introduces two new vertices per edge, generating nine subtriangles. In general, LOD n generates (n + 1)^2 subtriangles. To prevent cracking between Bézier triangles, each triangle in a mesh must be tessellated with the same LOD. This is a serious disadvantage, since a tiny triangle will be tessellated as much as a large triangle. Techniques such as adaptive tessellation (Section 17.6.2) and fractional tessellation (Section 17.6.1) can be used to avoid these problems.

One problem with PN triangles is that creases are hard to control, and often one needs to insert extra triangles near a desired crease. The continuity between Bézier triangles is only C^0, but they still look acceptable in many cases. This is mainly because the normals are continuous across triangles, so that a set of PN triangles mimics a G^1 surface. A better solution is suggested by Boubekeur et al. [181], where a vertex can have two normals, and two such connected vertices generate a crease. Note that to get good-looking texturing, C^1 continuity is required across borders between triangles (or patches). Also worth knowing is that cracks will appear if two adjacent triangles do not share the same normals. A technique to further improve the quality of the continuity across PN triangles is described by Grin [614]. Dyken et al. [401] present a technique inspired by PN triangles, where only the silhouettes as seen from the viewer are adaptively tessellated and, hence, become more curved. These silhouette curves are derived in similar ways as the PN triangle curves. To get smooth transitions, they blend between coarse silhouettes and tessellated silhouettes. For improved continuity, Fünfzig et al. [505] present PNG1 triangles, which is a modification of PN triangles that have G^1 continuity everywhere. McDonald and Kilgard [1164] present another extension of PN triangles, which can handle different normals on adjacent triangles.
