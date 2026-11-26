Next, some useful properties of Bézier patches will be presented. By setting \((u, v) = (0, 0)\), \((u, v) = (0, 1)\), \((u, v) = (1, 0)\), and \((u, v) = (1, 1)\) in Equation 17.32, it is simple to prove that a Bézier patch interpolates, that is, goes through, the corner control points, \(\mathbf{p}_{0,0}\), \(\mathbf{p}_{0,n}\), \(\mathbf{p}_{n,0}\), and \(\mathbf{p}_{n,n}\). Also, each boundary of the patch is described by a Bézier curve of degree \(n\) formed by the control points on the boundary. Therefore, the tangents at the corner control points are defined by these boundary Bézier curves. Each corner control point has two tangents, one in each of the \(u\)- and \(v\)-directions. As was the case for Bézier curves, the patch also lies within the convex hull of its control points, and

\(\sum_{i=0}^m \sum_{j=0}^n B_i^m(u) B_j^n(v) = 1\) (17.34)

for \((u, v) \in [0, 1] \times [0, 1]\). Finally, rotating the control points and then generating points on the patch is the same mathematically as (though usually faster than) generating points on the patch and then rotating those.

Partially differentiating Equation 17.32 gives [458] the equations below:

# Derivatives [patches]:

\(\frac{\partial \mathbf{p}(u, v)}{\partial u} = m \sum_{j=0}^n \sum_{i=0}^{m-1} B_i^{m-1}(u) B_j^n(v) [\mathbf{p}_{i+1,j} - \mathbf{p}_{i,j}],\)
\(\frac{\partial \mathbf{p}(u, v)}{\partial v} = n \sum_{i=0}^m \sum_{j=0}^{n-1} B_i^m(u) B_j^{n-1}(v) [\mathbf{p}_{i,j+1} - \mathbf{p}_{i,j}].\) (17.35)

As can be seen, the degree of the patch is reduced by one in the direction that is differentiated. The unnormalized normal vector is then formed as .

\(\mathbf{n}(u, v) = \frac{\partial \mathbf{p}(u, v)}{\partial u} \times \frac{\partial \mathbf{p}(u, v)}{\partial v}.\) (17.36)

In Figure 17.20, the control mesh together with the actual Bézier patch is shown. The effect of moving a control point is shown in Figure 17.21.

# Rational Bézier Patches

Just as the Bézier curve could be extended into a rational Bézier curve (Section 17.1.1), and thus introduce more degrees of freedom, so can the Bézier patch be extended into a rational Bézier patch:

\(\mathbf{p}(u, v) = \frac{\sum_{i=0}^m \sum_{j=0}^n w_{i,j} B_i^m(u) B_j^n(v) \mathbf{p}_{i,j}}{\sum_{i=0}^m \sum_{j=0}^n w_{i,j} B_i^m(u) B_j^n(v)}.\) (17.37)

Consult Farin's book [458] and Hoschek and Lasser's book [777] for information about this type of patch. Similarly, the rational Bézier triangle is an extension of the Bézier triangle, treated next.