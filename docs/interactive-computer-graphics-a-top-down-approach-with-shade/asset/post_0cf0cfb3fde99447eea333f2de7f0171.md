
requires continuity at the join point, without requiring interpolation of any data. Enforcing this condition gives one equation for the coefficients of M. There are clearly many sets of conditions that we can use; each set can define a different matrix.

We can take a shortcut to deriving the most popular matrix, by noting that we must use symmetric approximations at the join point. Hence, any evaluation of conditions on q(1) cannot use p_{i-2}, because this control point does not appear in the equation for p(u). Likewise, we cannot use p_{i+1} in any condition on p(0). Two conditions that satisfy this symmetry condition are

\(\mathbf{p}(0) = \mathbf{q}(1) = \frac{1}{6}(\mathbf{p}_{i-2} + 4\mathbf{p}_{i-1} + \mathbf{p}_i),\)

\(\mathbf{p}'(0) = \mathbf{q}'(1) = \frac{1}{2}(\mathbf{p}_i - \mathbf{p}_{i-2}).\)

If we write \(\mathbf{p}(u)\) in terms of the coefficient array \(\mathbf{c}\),

\(\mathbf{p}(u) = u^T \mathbf{c},\)

these conditions are

\(\mathbf{c}_0 = \frac{1}{6}(\mathbf{p}_{i-2} + 4\mathbf{p}_{i-1} + \mathbf{p}_i),\)

\(\mathbf{c}_1 = \frac{1}{2}(\mathbf{p}_i - \mathbf{p}_{i-2}).\)

We can apply the symmetric conditions at \(\mathbf{p}(1)\):

\(\mathbf{p}(1) = \mathbf{c}_0 + \mathbf{c}_1 + \mathbf{c}_2 + \mathbf{c}_3 = \frac{1}{6}(\mathbf{p}_{i-1} + 4\mathbf{p}_i + \mathbf{p}_{i+1}),\)

\(\mathbf{p}'(1) = \mathbf{c}_1 + 2\mathbf{c}_2 + 3\mathbf{c}_3 = \frac{1}{2}(\mathbf{p}_{i+1} - \mathbf{p}_{i-1}).\)

We now have four equations for the coefficients of \(\mathbf{c}\), which we can solve for a matrix \(\mathbf{M}_S\), the B-spline geometry matrix,

\[
\mathbf{M}_S = \frac{1}{6} \begin{bmatrix} 1 & 4 & 1 & 0 \\ -3 & 0 & 3 & 0 \\ 3 & -6 & 3 & 0 \\ -1 & 3 & -3 & 1 \end{bmatrix} .
\]

This particular matrix yields a polynomial that has several important properties.

We can see these properties by again examining the blending polynomials:

![](img/35e619ad054ed9864569136343c33f02_558_0.png)

FIGURE 10.23 Spline-blending functions.

\(\mathbf{b}(u) = \mathbf{M}_S^T \mathbf{u} = \frac{1}{6} \begin{bmatrix} (1-u)^3 \\ 4 - 6u^2 + 3u^3 \\ 1 + 3u + 3u^2 - 3u^3 \\ u^3 \end{bmatrix}.\)

These polynomials are shown in Figure 10.23. We can show, as we did for the Bézier polynomials, that

\(\sum_{i=0}^3 b_i(u) = 1,\)

and, in the interval \(1 > u > 0\),

\(1 > b_i(u) > 0.\)

Thus, the curve must lie in the convex hull of the control points, as shown in Figure 10.24. Note that the curve is used for only part of the range of the convex hull. We defined the curve to have \(C^1\) continuity; in fact, however, it has \(C^2\) continuity, as we can verify by computing \(\mathbf{p}'(u)\) at \(u=0\) and \(u=1\) and seeing that the values are the same for the curves on the right and left. It is for this reason that spline curves are so important. From a physical point of view, metal will bend such that the second derivative is continuous. From a visual perspective, a curve made of cubic segments with \(C^2\) continuity will be seen as smooth, even at the join points.

![](img/35e619ad054ed9864569136343c33f02_558_1.png)

FIGURE 10.24 Convex hull for spline curve.

Although we have used the same control-point data as those we used for the Bézier cubic to derive a smoother cubic curve, we must be aware that we are doing three times the work that we would do for Bézier or interpolating cubics. The reason is that we are using the curve between only control point \(i-1\) and control point \(i\). A Bézier curve using the same data would be used from control point \(i-2\) to control point \(i + 1\). Hence, each time we add a control point, a new spline curve must be computed, whereas for Bézier curves, we add the control points three at a time.

- 7. If we are concerned with only \(G^1\), rather than with \(C^2\), continuity, we can use the extra degrees of freedom to give additional flexibility in the design of the curves; see Barsky [Bar83].

## 10.7.2 B-Splines and Basis

Instead of looking at the curve from the perspective of a single interval, we can gain additional insights by looking at the curve from the perspective of a single control point. Each control point contributes to the spline in four adjacent intervals. This property guarantees the locality of the spline; that is, if we change a single control point, we can affect the resulting curve in only four adjacent intervals. Consider the control point \(p_i\). In the interval between \(u = 0\) and \(u = 1\), it is multiplied by the blending polynomial \(b_i(u)\). It also contributes to the interval on the left through \(q(u)\). In this interval, its contribution is \(b_i(u + 1)\)—we must shift the value of \(u\) by 1 to the left for this interval.

The total contribution of a single control point can be written as \(B_i(u)p_i\) where \(B_i\) is the function

$$
B_i(u) = \begin{cases} 0 & u < i - 2, \\ b_0(u + 2) & i - 2 \le u < i - 1, \\ b_1(u + 1) & i - 1 \le u < i, \\ b_2(u) & i \le u < i + 1, \\ b_3(u - 1) & i + 1 \le u < i + 2, \\ 0 & u \ge i + 2. \end{cases}
$$

This function is pictured in Figure 10.25. Given a set of control points \(p_0 \dots p_m\), we can write the entire spline with the single expression$^8$

$$
\mathbf{p}(u) = \sum_{i=1}^{m-1} B_i(u)\mathbf{p}_i.
$$

This expression shows that for the set of functions \(B(u - i)\), each member is a shifted version of a single function, and the set forms a basis for all our cubic B-spline curves. Given a set of control points, we form a piecewise polynomial curve \(p(u)\) over the whole interval as a linear combination of basis functions. Figure 10.26 shows the function and the contributions from the individual basis functions. The general theory of splines that we develop in Section 10.8 expands this view by allowing higher-degree polynomials in the intervals and by allowing different polynomials in different intervals.

## 10.7.3 Spline Surfaces

B-spline surfaces can be defined in a similar way. If we start with the B-spline blending functions, the surface patch is given by

![](img/35e619ad054ed9864569136343c33f02_560_0.png)

FIGURE 10.25 Spline basis function.

![](img/35e619ad054ed9864569136343c33f02_560_1.png)

FIGURE 10.26 Approximating function over interval.

![](img/35e619ad054ed9864569136343c33f02_560_2.png)

FIGURE 10.27 Spline surface patch.

$$
p(u, v) = \sum_{i=0}^{3} \sum_{j=0}^{3} b_i(u) b_j(v) p_{ij}.
$$

This expression is of the same form as are those for our other surface patches, but as we can see from Figure 10.27, we use the patch over only the central area, and we must do nine times the work that we would do with the Bézier patch. However, because of inheritance of the convex-hull property and the additional continuity at the edges of the B-spline curves, the B-spline patch is considerably smoother than a Bézier patch constructed from the same data would be.

## 10.8 GENERAL B-SPLINES

Suppose that we have a set of control points, p0, ... pm. The general approximation problem is to find a function p(u) = [ x(u) y(u) z(u) ]^T, defined over an interval $u_{max} \ge u \ge u_{min}$ that is smooth and is close, in some sense, to the control points. Suppose we have a set of values \(\{u_k\}\), called **knots**, such that

$u_{min} = u_0 \le u_1 \le ... \le u_n = u_{max}$.

We call the sequence $u_0, u_1, ..., u_n$, the **knot array**$^9$. In splines, the function \(\mathbf{p}(u)\) is a polynomial of degree \(d\) between the knots,

\(\mathbf{p}(u) = \sum_{j=0}^d \mathbf{c}_j u^j, \quad u_k < u < u_{k+1}.\)

Thus, to specify a spline of degree \(d\), we must specify the \(n(d+1)\) three-dimensional coefficients \(\mathbf{c}_p\). We get the required conditions by applying various continuity requirements at the knots and interpolation requirements at control points.

For example, if \(d=3\), then we have a cubic polynomial in each interval, and, for a given \(n\), we must specify \(4n\) conditions. There are \(n-1\) internal knots. If we want \(C^2\) continuity at the knots, we have \(3n-3\) conditions. If in addition we want to interpolate the \(n+1\) control points, we have a total of \(4n-2\) conditions. We can pick the other two conditions in various ways, such as by fixing the slope at the ends of the curve. However, this particular spline is global; we must solve a set of \(4n\) equations in \(4n\) unknowns, and each coefficient will depend on all the control points. Thus, although such a spline provides a smooth curve that interpolates the control points, it is not well suited to computer graphics and CAD.

## 10.8.1 Recursively Defined B-Splines

The approach taken in B-splines is to define the spline in terms of a set of basis, or blending, functions, each of which is nonzero over only the regions spanned by a few knots. Thus, we write the function \(\mathbf{p}(u)\) as an expansion:

\(\mathbf{p}(u) = \sum_{i=0}^m B_{i,d}(u)\mathbf{p}_i,\)

where each function \(B_{i,d}(u)\) is a polynomial of degree \(d\), except at the knots, and is zero outside the interval \((u_{min}, u_{max})\). The name _B-splines_ comes from the term _basis splines_, in recognition that the set of functions \(\{B_{i,d}(u)\}\) forms a basis for the given knot sequence and degree. Although there are numerous ways to define basis splines, of particular importance is the set of splines defined by the **Cox-deBoor recursion**.$^{10}$

$$
B_{i0} = \begin{cases} 1, & u_k \le u \le u_{k+1} \\ 0, & \text{otherwise} \end{cases}
$$
