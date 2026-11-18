$u_{max} \ge u \ge u_{min}$ that is smooth and is close, in some sense, to the control points. Suppose we have a set of values $\{u_k\}$, called **knots**, such that

$u_{min} = u_0 \le u_1 \le ... \le u_n = u_{max}$.

We call the sequence $u_0, u_1, ..., u_n$, the **knot array**$^9$. In splines, the function $\mathbf{p}(u)$ is a polynomial of degree $d$ between the knots,

$\mathbf{p}(u) = \sum_{j=0}^d \mathbf{c}_j u^j, \quad u_k < u < u_{k+1}$.

Thus, to specify a spline of degree $d$, we must specify the $n(d+1)$ three-dimensional coefficients $\mathbf{c}_p$. We get the required conditions by applying various continuity requirements at the knots and interpolation requirements at control points.

For example, if $d=3$, then we have a cubic polynomial in each interval, and, for a given $n$, we must specify $4n$ conditions. There are $n-1$ internal knots. If we want $C^2$ continuity at the knots, we have $3n-3$ conditions. If in addition we want to interpolate the $n+1$ control points, we have a total of $4n-2$ conditions. We can pick the other two conditions in various ways, such as by fixing the slope at the ends of the curve. However, this particular spline is global; we must solve a set of $4n$ equations in $4n$ unknowns, and each coefficient will depend on all the control points. Thus, although such a spline provides a smooth curve that interpolates the control points, it is not well suited to computer graphics and CAD.

# 10.8.1 Recursively Defined B-Splines

The approach taken in B-splines is to define the spline in terms of a set of basis, or blending, functions, each of which is nonzero over only the regions spanned by a few knots. Thus, we write the function $\mathbf{p}(u)$ as an expansion:

$\mathbf{p}(u) = \sum_{i=0}^m B_{i,d}(u)\mathbf{p}_i,$

where each function $B_{i,d}(u)$ is a polynomial of degree $d$, except at the knots, and is zero outside the interval $(u_{min}, u_{max})$. The name _B-splines_ comes from the term _basis splines_, in recognition that the set of functions $\{B_{i,d}(u)\}$ forms a basis for the given knot sequence and degree. Although there are numerous ways to define basis splines, of particular importance is the set of splines defined by the **Cox-deBoor recursion**.$^{10}$

$B_{i0} = \begin{cases} 1, & u_k \le u \le u_{k+1} \\ 0, & \text{otherwise} \end{cases}$