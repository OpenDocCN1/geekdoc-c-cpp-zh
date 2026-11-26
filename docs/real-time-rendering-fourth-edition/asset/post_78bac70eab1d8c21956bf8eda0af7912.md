
The distance $l$ starts at $\infty$. As objects are successfully intersected, $l$ is updated with the intersection distance. Once $l$ is set, the ray becomes a line segment for testing. In the ray/object intersection tests we will be discussing, we will normally not include $l$ in the discussion. If you wish to use $l$, all you have to do is perform the ordinary ray/object test, then check $l$ against the intersection distance computed and take the appropriate action.

When talking about surfaces, we distinguish *implicit* surfaces from *explicit* surfaces. An implicit surface is defined by Equation 22.2:

$$f(\mathbf{p}) = f(p_x, p_y, p_z) = 0.$$

Here, $\mathbf{p}$ is any point on the surface. This means that if you have a point that lies on the surface and you plug this point into $f$, then the result will be 0. Otherwise, the result from $f$ will be nonzero. An example of an implicit surface is $p_x^2 + p_y^2 + p_z^2 = r^2$, which describes a sphere located at the origin with radius $r$. It is easy to see that this can be rewritten as $f(\mathbf{p}) = p_x^2 + p_y^2 + p_z^2 - r^2 = 0$, which means that it is indeed implicit. Implicit surfaces are briefly covered in Section 17.3, while modeling and rendering with a wide variety of implicit surface types is well covered in Gomes et al. [558] and de Araújo et al. [67].

An explicit surface, on the other hand, is defined by a vector function $\mathbf{f}$ and some parameters $(\rho, \phi)$, rather than a point on the surface. These parameters yield points, $\mathbf{p}$, on the surface. Equation 22.3 below shows the general idea:

$$\mathbf{p} = \begin{pmatrix} p_x \\ p_y \\ p_z \end{pmatrix} = \mathbf{f}(\rho, \phi) = \begin{pmatrix} f_x(\rho, \phi) \\ f_y(\rho, \phi) \\ f_z(\rho, \phi) \end{pmatrix}.$$

An example of an explicit surface is again the sphere, this time expressed in spherical coordinates, where $\rho$ is the latitude and $\phi$ longitude, as shown in Equation 22.4:

$$\mathbf{f}(\rho, \phi) = \begin{pmatrix} r \sin \rho \cos \phi \\ r \sin \rho \sin \phi \\ r \cos \rho \end{pmatrix}.$$

As another example, a triangle, $\Delta v_0 v_1 v_2$, can be described in explicit form like this: $\mathbf{t}(u, v) = (1 - u - v)v_0 + uv_1 + uv_2$, where $u \ge 0, v \ge 0$ and $u + v \le 1$ must hold.

Finally, we shall give definitions of some common bounding volumes other than the sphere.

Definition. An *axis-aligned bounding box* (also called a *rectangular box*), AABB for short, is a box whose faces have normals that coincide with the standard basis axes. For example, an AABB $A$ is described by two diagonally opposite points, $\mathbf{a}^{\min}$ and $\mathbf{a}^{\max}$, where $\mathbf{a}^{\min} \le \mathbf{a}^{\max}, \forall i \in \{x, y, z\}$.

Figure 22.2 contains an illustration of a three-dimensional AABB together with notation.

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_968_0.png)

Figure 22.2. A three-dimensional AABB, A, with its extreme points, a^min and a^max, and the axes of the standard basis.

Definition. An oriented bounding box, OBB for short, is a box whose faces have normals that are all pairwise orthogonal--i.e., it is an AABB that is arbitrarily rotated. An OBB, B, can be described by the center point of the box, b^c, and three normalized vectors, b^1, b^2, and b^3, that describe the side directions of the box. Their respective positive half-lengths are denoted h^B_1, h^B_2, and h^B_3, which is the distance from b^c to the center of the respective face.

A three-dimensional OBB and its notation are depicted in Figure 22.3.

Definition. A k-DOP (discrete oriented polytope) is defined by k/2 (where k is even) normalized normals (orientations), n_i, 1 <= i <= k/2, and with each n_i, two associated scalar values d^min_i and d^max_i, where d^min_i < d^max_i. Each triple (n_i, d^min_i, d^max_i) describes a slab, S_i, which is the volume between the two planes, pi^min_i: n_i * x = d^min_i and pi^max_i: n_i * x = d^max_i, and where the intersection of all slabs, ⋂ S_i, is the actual k-DOP volume. The k-DOP is defined as the tightest set of slabs that bound the object [435]. AABBs and OBBs can be represented as 6-DOPs, as each has six planes defined by three slabs. Figure 22.4 depicts an 8-DOP in two dimensions.

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_969_0.png)

Figure 22.4. An example of a two-dimensional 8-DOP for a tea cup, with all normals, n_1, shown along with the first slab, S_1, and the “near” and “far” of the slab: d_1^min and d_1^max.

For the definition of a convex polyhedron, it is useful to use the concept of half-spaces of a plane. The positive half-space includes all points x where n · x + d ≥ 0, and the negative half-space is n · x + d ≤ 0.

Definition. A convex polyhedron is a finite volume defined by the intersection of the negative half-spaces of p planes, where the normal of each plane points away from the polyhedron.

AABBs, OBBs, and k-DOPs, as well as any view of any frustum, are all particular forms of convex polyhedra. More complex k-DOPs and convex polyhedra are used primarily for collision detection algorithms, where computing precise intersection of the underlying meshes can be costly. The extra planes used to form these bounding volumes can trim additional volume from the object and so justify the additional cost involved.

Two other bounding volumes of interest are line swept spheres and rectangle swept spheres. These are also more commonly called capsules and lozenges, respectively; and examples are shown in Figure 22.5.

A separating axis is a line in which two objects that do not overlap (are disjoint) have projections onto that line that also do not overlap. Similarly, where a plane can be inserted between two three-dimensional objects, that plane’s normal defines a separating axis. An important tool for intersection testing [576, 592] follows, one that works for convex polyhedra such as AABBs, OBBs, and k-DOPs. It is an aspect of the separating hyperplane theorem [189].

![](img/5bc93002f7e4b0c54e3e2cd28260d1e7_970_0.png)

Figure 22.5. A line swept sphere and rectangle swept sphere, a.k.a. capsule and lozenge.

### Separating Axis Test (SAT)

For any two arbitrary, convex, disjoint polyhedra, A and B, there exists at least one separating axis where the projections of the polyhedra, which form intervals on the axis, are also disjoint. This does not hold if one object is concave. For example, the walls of a well and a bucket inside may not touch, but no plane can divide them. Furthermore, if A and B are disjoint, then they can be separated by an axis that is orthogonal (i.e., by a plane that is parallel) to one of the following [577]:

- 1. A face of A.
- 2. A face of B.
- 3. An edge from each polyhedron (e.g., a cross product).

The first two tests say that if one object is entirely on the far side of any face of the other object, they cannot overlap. With the faces handled by the first two tests, the last test is based on the edges of the objects. To separate the objects with the third test, we want to squeeze in a plane (whose normal is the separating axis) as close to both objects as possible, and such a plane cannot lie any closer to an object than on one of its edges. So, the separating axes to test are formed by the cross product of an edge from each of the two objects. This test is illustrated for two boxes in Figure 22.6.

Note that the definition of a convex polyhedron is liberal here. A line segment and a convex polygon such as a triangle are also convex polyhedra (though degenerate, since they enclose no volume). A line segment A does not have a face, so the first test disappears. This test is used in deriving the triangle/box overlap test in Section 22.12 and the OBB/OBB overlap test in Section 22.13.5. Gregorius [597] notes an important optimization for any intersection test using the separating axis: temporal coherence. If a separating axis was found in this frame, store this axis as the first to test for the pair of objects in the next frame.
