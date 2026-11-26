![](bbox=[0.35, 0.1, 0.65, 0.22])

Figure 22.20. Illustration of the screw vector b - a in the direction of d - c.

In this implementation, there is heavy use of 4 x 4 determinants from four three-dimensional vectors, a, b, c, and d:

```
[a, b, c, d] = | ax bx cx dx |
               | ay by cy dy |
               | az bz cz dz |
               | 1  1  1  1  |
      = (d - a) · ((b - a) × (c - a)).   (22.20)
```

Geometrically, Equation 22.20 has an intuitive interpretation. The cross product, (b - a) × (c - a), can be seen as computing the normal of a triangle, Δabc. By taking the dot product between this normal and the vector from a to d, we get a value that is positive if d is in the positive half-space of the triangle's plane, Δabc. An alternative interpretation is that the sign of the determinant tells us whether a screw in the direction of b - a turns in the same direction as indicated by d - c. This is illustrated in Figure 22.20.

We first determine whether T2 intersects with π1, and vice versa. This can be done using the specialized determinants from Equation 22.20 by evaluating [q1, q2, q0, p1], [q1, q2, q0, p2], and [q1, q2, q0, p3]. The first test is equivalent to computing the normal of T2, and then testing which half-space the point p1 is in. If the signs of these determinants are the same and nonzero, there can be no intersection, and the test ends. If all are zero, the triangles are coplanar, and a separate test is performed to handle this case. Otherwise, we continue testing whether T2 intersects with π1, using the same type of test.

At this point, two intervals, I1 = [i, j] and I2 = [k, l], on L are to be computed, where I1 is computed from T1 and I2 from T2. To do this, the vertices for each triangle are reordered so the first vertex is alone on one side of the other triangle's plane. If I1 overlaps with I2, then the two triangles intersect, and this occurs only if k ≤ j and i ≤ l. To implement k ≤ j, we can use the sign test of the determinant (Equation 22.20), and note that j is derived from [p1, p2, q0] and k from [q1, q2]. Using the interpretation of the "screw test" of the determinant computation, we can conclude that k ≤ j if ([p1, q1, q2] ≤ 0.

```
[p1, p2, q1, q2] ≤ 0 and ([p1, p2, q3, q1] ≤ 0.   (22.21)
```

The entire test starts with six determinant tests, and the first three share the first arguments, so many computations can be shared. In principle, the determinant can be