
∀i ∈ {u, v, w}. The next step is to compute the variables in Equation 22.10:

t^{min} = max(t_u^{min}, t_v^{min}, t_w^{min}),
t^{max} = min(t_u^{max}, t_v^{max}, t_w^{max}).
(22.10)

Now, the clever test: If t^{min} ≤ t^{max}, then the line defined by the ray intersects the box; otherwise it misses. In other words, we find the near and far intersection distances for each slab. If the farthest “near” distance we found is less than or equal to the nearest “far” distance, then the line defined by the ray hits the box. You should convince yourself of this by inspecting the illustration on the right side of Figure 22.12. These two distances define intersection points for the line, so if the nearest “far” distance is not negative, the ray itself hits the box, i.e., the box is not behind the ray.

Pseudocode for the ray/OBB intersection test, between an OBB (A) and a ray (described by Equation 22.11) follows. The code returns a boolean indicating whether or not the ray intersects the OBB (INTERSECT or REJECT), and the distance to the intersection point (if it exists). Recall that for an OBB A, the center is denoted a^c, and a^u, a^v, and a^w are the normalized side directions of the box; h_u, h_v, and h_w are the positive half-lengths (from the center to a box face).

```
RayOBBIntersect(o, d, A)
returns ({REJECT, INTERSECT}, t);
t^{min} = -∞
t^{max} = ∞
p = a^c - o
for each i ∈ {u, v, w}
    e = a^i · p
    f = a^i · d
    if(|f| > ε)
        t_1 = (e + h_i)/f
        t_2 = (e - h_i)/f
        if(t_1 > t_2) swap(t_1, t_2);
        if(t_1 > t^{min}) t^{min} = t_1
        if(t_2 < t^{max}) t^{max} = t_2
        if(t^{min} > t^{max}) return (REJECT, 0);
        if(t^{max} < 0) return (REJECT, 0);
    else if(-e - h_i > 0 or -e + h_i < 0) return (REJECT, 0);
if(t^{min} > 0) return (INTERSECT, t^{min});
else return (INTERSECT, t^{max});
```

Line 7 checks whether the ray direction is not perpendicular to the normal direction of the slab currently being tested. In other words, it tests whether the ray is not parallel to the slab planes and so can intersect them. Note that ε is a minuscule number here, on the order of \(10^{-20}\), simply to avoid overflow when the division occurs. Lines 8 and 9 show a division by \(f\); in practice, it is usually faster to compute \(1/f\) once and multiply by this value, since division is often expensive. Line 10 ensures that the minimum of \(t_1\) and \(t_2\) is stored in \(t_1\), and consequently the maximum of these is stored in \(t_2\). In practice, the swap does not have to be made; instead lines 11 and 12 can be repeated for the branch, and \(t_1\) and \(t_2\) can change positions there. Should line 13 return, then the ray misses the box, and similarly, if line 14 returns, then the box is behind the ray origin. Line 15 is executed if the ray is parallel to the slab (and so cannot intersect it); it tests if the ray is outside the slab. If so, then the ray misses the box and the test terminates. For even faster code, Haines discusses a way of unwinding the loop and thereby avoiding some code [640].

There is an additional test not shown in the pseudocode that is worth adding in actual code. As mentioned when we defined the ray, we usually want to find the closest object. So, after line 15, we could also test whether \(t^{\text{min}} \ge l\), where \(l\) is the current ray length. This effectively treats the ray as a line segment. If the new intersection is not closer, the intersection is rejected. This test could be deferred until after the early ray/OBB test has been completed, but it is usually more efficient to try for an early rejection inside the loop.

There are other optimizations for the special case of an OBB that is an AABB. Lines 5 and 6 change to \(e = p_i\) and \(f = d_i\), which makes the test faster. Normally the \(\mathbf{a}^{\text{min}}\) and \(\mathbf{a}^{\text{max}}\) corners of the AABB are used on lines 8 and 9, so the addition and subtraction is avoided. Kay and Kajiya [877] and Smits [1668] note that line 7 can be avoided by allowing division by 0 and interpreting the processor's results correctly. Kensler [1629] gives code for a minimal version of this test. Williams et al. [1887] provide implementation details to handle division by 0 correctly, along with other optimizations. Aila et al. [16] show how the maximum of minimums test, or vice versa, can be performed in a single GPU operation on some NVIDIA architectures. It is also possible to derive a test using SAT for the ray and box, but then the intersection distance is not part of the result, which is often useful.

A generalization of the slabs method can be used to compute the intersection of a ray with a \(k\)-DOP, frustum, or any convex polyhedron; code is available on the web [641].

## 22.7.2 Ray Slope Method

In 2007 Eisemann et al. [410] presented a method of intersecting boxes that appears to be faster than previous methods. Instead of a three-dimensional test, the ray is tested against three projections of the box in two dimensions. The key idea is that for each two-dimensional test, there are two box corners that define the extreme extents of what the ray “sees,” akin to the silhouette edges of a model. To intersect this projection of the box, the slope of the ray must be between the two slopes defined by the ray’s origin and these two points. If this test passes for all three projections, the ray must hit the box. The method is extremely fast because some of the comparison terms rely entirely on the ray's values. By computing these terms once, the ray can then efficiently be compared against a large number of boxes. This method can return just whether the box was hit, or can also return the intersection distance, at a little additional cost.

## 22.8 Ray/Triangle Intersection

In real-time graphics libraries and APIs, triangle geometry is usually stored as a set of vertices with associated shading normals, and each triangle is defined by three such vertices. The normal of the plane in which the triangle lies is often not stored, in which case it must be computed if needed. There exist many different ray/triangle intersection tests, and many of them first compute the intersection point between the ray and the triangle's plane. Thereafter, the intersection point and the triangle vertices are projected on the axis-aligned plane (xy, yz, or xz) where the area of the triangle is maximized. By doing this, we reduce the problem to two dimensions, and we need only decide whether the (two-dimensional) point is inside the (two-dimensional) triangle. Several such methods exist, and they have been reviewed and compared by Haines [642], with code available on the web. See Section 22.9 for one popular algorithm using this technique. A wealth of algorithms have been evaluated for different CPU architectures, compilers, and hit ratios [1065], and it could not be concluded that there is a single best test in all cases.

Here, the focus will be on an algorithm that does not presume that normals are precomputed. For triangle meshes, this can amount to significant memory savings. For dynamic geometry we do not need to recompute the plane equation of the triangle every frame. Instead of testing a ray against the triangle's plane and then checking the intersection point for inclusion inside a two-dimensional version of the triangle, the check is performed against just the triangle's vertices. This algorithm, along with optimizations, was discussed by Möller and Trumbore [1231], and their presentation is used here. Kensler and Shirley [882] noted that most ray/triangle tests operating directly in three dimensions are computationally equivalent. They develop new tests using SSE to test four rays against a triangle, and use a genetic algorithm to find the best order of the operations in this equivalent test. Code for the best-performing test is in their paper. Note that there is a wealth of different methods for this. For example, Baldwin and Weber [96] provide a method with a different space-speed trade-off. One potential problem with this class of tests is that a ray exactly intersecting a triangle's edge or vertex may be judged to miss the triangle. This means that a ray could potentially pass through a mesh by hitting an edge shared by two triangles. Woop et al. [1906] present a ray/triangle intersection test that is watertight on both edges and vertices. Performance is a bit lower depending on which type of traversal is used.

The ray from Equation 22.1 is used to test for intersection with a triangle defined by three vertices, p1, p2, and p3—i.e., Δp1p2p3.
