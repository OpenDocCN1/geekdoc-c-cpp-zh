![](bbox=[0.1, 0.1, 0.85, 0.28])

Figure 17.34. Left: a non-rounded box, whose signed distance function is ||max(|p - d, 0)||, where p is the point to be tested and d's components are the half sides as shown. Note that |p| makes the rest of the computations occur in the top right quadrant (in 2D). Subtracting d means that |p_x| - d_x will be negative if p is inside the box along x, and likewise for the other axes. Only positive values matter, so we clamp them at zero using max(..., 0). The norm ||...|| of the clamped vector d gives the closest distance to the box sides, and this means that the signed distance field outside the box gets rounded if more than one value is positive after evaluating max(). Right: the rounded box is obtained by subtracting r from the non-rounded box, which expands the box by r in all directions.

The normal of an implicit surface is described by the partial derivatives, called the gradient and denoted \(\nabla f\):

```
\(\nabla f(x,y,z) = \left( \frac{\partial f}{\partial x} \frac{\partial f}{\partial y} \frac{\partial f}{\partial z} \right).\) (17.55)
```

To be able to evaluate it exactly, f in Equation 17.55 must be differentiable, and thus also continuous. In practice, one often use a numerical technique called central differences, which samples using the scene function f [485]:

```
\(\nabla f_s \approx f(\mathbf{p} + \epsilon \mathbf{e}_x) - f(\mathbf{p} - \epsilon \mathbf{e}_x).\) (17.56)
```

and similarly for \(\nabla f_y\) and \(\nabla f_z\). Recall that \(\mathbf{e}_x = (1,0,0)\), \(\mathbf{e}_y = (0,1,0)\), and \(\mathbf{e}_z = (0,0,1)\) and that \(\epsilon\) is a small number.

To build a scene with the primitives in Equation 17.54, the union operator, \(\cup\), is used. For example, \(f(\mathbf{p}) = f_x(\mathbf{p}) \cup f_z(\mathbf{p})\) is a scene consisting of a sphere and a plane. The union operator is implemented by taking the smallest of its two operands, since we want to find the surface closest to \(\mathbf{p}\). Translation is done by translating \(\mathbf{p}\) before calling the signed distance function, i.e., \(f_x(\mathbf{p} - \mathbf{t}, 1)\) is a sphere translated by \(\mathbf{t}\). Rotations and other transformations can be done in the same spirit, i.e., with the inverse transform applied to \(\mathbf{p}\). It is also straightforward to repeat an object over the entire space by using \(r = \text{mod}(\mathbf{p}, C) - 0.5\epsilon\) instead of \(\mathbf{p}\) in the argument to the signed distance function.

Blending of implicit surfaces is a nice feature that can be used in what is often referred to as blobby modeling [161], soft objects, or metaballs [67, 558]. See Figure 17.35 for some examples. The basic idea is to use several simple primitives, such