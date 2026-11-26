

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_991_0.png)

Figure 22.18. An axis-aligned box with center, c, and positive half diagonal, h, is tested against a plane, π. The idea is to compute the signed distance, s, from the center of the box to the plane, and compare that to the “extent,” e, of the box. The vectors g^i are the different possible diagonals of the two-dimensional box, where h is equal to g^i in this example. Note also that the signed distance s is negative, and its magnitude is larger than e, indicating that the box is inside the plane (s + e < 0).

Why is this equivalent to finding the maximum of the eight different half diagonal projections? These eight half diagonals are the combinations: g^i = (±h_x, ±h_y, ±h_z), and we want to compute g^i · n for all eight i. The dot product g^i · n will reach its maximum when each term in the dot product is positive. For the x-term, this will happen when n_x has the same sign as h_x^i, but since we know that h_x is positive already, we can compute the max term as h_x |n_x|. Doing this for y and z as well gives us Equation 22.18.

Next, we compute the signed distance, s, from the center point, c, to the plane. This is done with: s = c · n + d. Both s and e are illustrated in Figure 22.18. Assuming that the “outside” of the plane is the positive half-space, we can simply test if s - e > 0, which then indicates that the box is fully outside the plane. Similarly, s + e < 0 indicates that the box is fully inside. Otherwise, the box intersects the plane. This technique is based on ideas by Ville Miettinen and his clever implementation. Pseudocode is below:

```
PlaneAABBIntersect(B, π)
returns({OUTSIDE, INSIDE, INTERSECTING});
1 : c = (b^max + b^min)/2
2 : h = (b^max - b^min)/2
3 : e = h_x|n_x| + h_y|n_y| + h_z|n_z|
4 : s = c · n + d
5 : if(s - e > 0) return (OUTSIDE);
6 : if(s + e < 0) return (INSIDE);
10 : return (INTERSECTING);
```

## 22.10.2 OBB

Testing an OBB against a plane differs only slightly from the AABB/plane test from the previous section. It is only the computation of the “extent” of the box that needs to be changed, which is done as

$e = h_u^B |\mathbf{n} \cdot \mathbf{b}^u| + h_v^B |\mathbf{n} \cdot \mathbf{b}^v| + h_w^B |\mathbf{n} \cdot \mathbf{b}^w|$. (22.19)

Recall that $(\mathbf{b}^u, \mathbf{b}^v, \mathbf{b}^w)$ are the coordinate system axes (see the definition of the OBB in Section 22.2) of the OBB, and $(h_u^B, h_v^B, h_w^B)$ are the lengths of the box along these axes.

## 22.11 Triangle/Triangle Intersection

Since graphics hardware uses the triangle as its most important (and optimized) drawing primitive, it is only natural to perform collision detection tests on this kind of data as well. So, the deepest levels of a collision detection algorithm typically have a routine that determines whether or not two triangles intersect. Given two triangles $T_1 = \Delta \mathbf{p}_1 \mathbf{p}_2 \mathbf{p}_3$ and $T_2 = \Delta \mathbf{q}_1 \mathbf{q}_2 \mathbf{q}_3$ (which lie in the planes $\pi_1$ and $\pi_2$, respectively), we want to determine whether or not they intersect.

From a high level, it is common to start by checking whether $T_1$ intersects with $\pi_2$, and whether $T_2$ intersects with $\pi_1$ [1232]. If either of these tests fails, there can be no intersection. Assuming the triangles are not coplanar, we know that the intersection of the planes, $\pi_1$ and $\pi_2$, will be a line, $L$. This is illustrated in Figure 22.19. From the figure, it can be concluded that if the triangles intersect, their intersections on $L$ will also have to overlap. Otherwise, there will be no intersection. There are different ways to implement this, and we present the method by Guigue and Devillers [622] next.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_992_0.png)

Figure 22.19. Triangles and the planes in which they lie. Intersection intervals are marked in red in both figures. Left: the intervals along the line $L$ overlap, as well as the triangles. Right: there is no intersection; the two intervals do not overlap.

![](img/bffdecfaf53fc21ac40176e9d3f5c4c8_993_0.png)

Figure 22.20. Illustration of the screw vector b – a in the direction of d – c.

In this implementation, there is heavy use of 4 x 4 determinants from four three-dimensional vectors, a, b, c, and d:

```
[a, b, c, d] = - | a_x b_x c_x d_x | = (d - a) · ((b - a) × (c - a)). (22.20)
         | a_y b_y c_y d_y |
         | a_z b_z c_z d_z |
         | 1   1   1   1   |
```

Geometrically, Equation 22.20 has an intuitive interpretation. The cross product, (b – a) × (c – a), can be seen as computing the normal of a triangle, Δabc. By taking the dot product between this normal and the vector from a to d, we get a value that is positive if d is in the positive half-space of the triangle’s plane, Δabc. An alternative interpretation is that the sign of the determinant tells us whether a screw in the direction of b – a turns in the same direction as indicated by d – c. This is illustrated in Figure 22.20.

We first test whether T1 intersects with π2, and vice versa. This can be done using the specialized determinants from Equation 22.20 by evaluating [q1, q2, q3, p1], [q1, q2, q3, p2], and [q1, q2, q3, p3]. The first test is equivalent to computing the normal of T2, and then testing which half-space the point p1 is in. If the signs of these determinants are the same and nonzero, there can be no intersection, and the test ends. If all are zero, the triangles are coplanar, and a separate test is performed to handle this case. Otherwise, we continue testing whether T2 intersects with π1, using the same type of test.

At this point, two intervals, I1 = [i, j] and I2 = [k, l], on L are to be computed, where I1 is computed from T1 and I2 from T2. To do this, the vertices for each triangle are reordered so the first vertex is alone on one side of the other triangle’s plane. If I1 overlaps with I2, then the two triangles intersect, and this occurs only if k ≤ j and i ≤ l. To implement k ≤ j, we can use the sign of the determinant (Equation 22.20), and note that k is derived from p1p2, and k from q1q2. Using the interpretation of the “screw test” of the determinant computation, we can conclude that k ≤ j if [p1, p2, q1, q2] ≤ 0.

[p1, p2, q1, q2] ≤ 0 and [p1, p2, q3, q1] ≤ 0. (22.21)

The entire test starts with six determinant tests, and the first three share the first arguments, so many computations can be shared. In principle, the determinant can be computed using many smaller 2 x 2 subdeterminants, and when these occur in more than one 4 x 4 determinant, the computations can be shared. There is code on the web for this test [622], and it is also possible to augment the code to compute the actual line segment of intersection.

If the triangles are coplanar, they are projected onto the axis-aligned plane where the areas of the triangles are maximized (Section 22.9). Then, a simple two-dimensional triangle-triangle overlap test is performed. First, test all closed edges (i.e., including endpoints) of T1 for intersection with the closed edges of T2. If any intersection is found, the triangles intersect. Otherwise, we must test whether T1 is entirely contained in T2 or vice versa. This can be done by performing a point-in-triangle test (Section 22.8) for one vertex of T1 against T2, and vice versa.

Note that the separating axis test (see page 947) can be used to derive a triangle/triangle overlap test. We instead presented a test by Guigue and Devillers [622], which is faster than using SAT. Other algorithms exist for performing triangle/triangle intersection [713, 1619, 1787] as well. Architectural and compiler differences, as well as variation in expected hit ratios, mean that we cannot recommend a single algorithm that always performs best. Note that precision problems can occur as with any geometrical tests. Robbins and Whitesides [1501] use the exact arithmetic by Shewchuk [1624] to avoid this.

## 22.12 Triangle/Box Intersection

This section presents an algorithm for determining whether a triangle intersects an axis-aligned box. Such a test is useful for voxelization and for collision detection.

Green and Hatch [581] present an algorithm that can determine whether an arbitrary polygon overlaps a box. Akenine-Möller [21] developed a faster method that is based on the separating axis test (page 947), and which we present here. Triangle/sphere testing can also be performed using this test, see Ericson's article [440] for details.

We focus on testing an axis-aligned bounding box (AABB), defined by a center c, and a vector of half lengths, h, against a triangle Δu0u1u2. To simplify the tests, we first move the box and the triangle so that the box is centered around the origin, i.e., vi = ui - c, i ∈ {0, 1, 2}. This translation and the notation used is shown in Figure 22.21. To test against an oriented box, we would first rotate the triangle vertices by the inverse box transform, then use the test here. Based on the separating axis test (SAT), we test the following 13 axes:

- 1. [3 tests] e0 = (1, 0, 0), e1 = (0, 1, 0), e2 = (0, 0, 1) (the normals of the AABB). In other words, test the AABB against the minimal AABB around the triangle.
- 2. [1 test] n, the normal of Δu0u1u2. We use a fast plane/AABB overlap test (Section 22.10.1), which tests only the two vectors of the box diagonal whose direction is most closely aligned to the normal of the triangle.

