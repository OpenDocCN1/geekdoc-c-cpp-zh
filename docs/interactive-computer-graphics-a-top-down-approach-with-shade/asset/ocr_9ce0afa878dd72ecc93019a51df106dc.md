point $i + 1$. Hence, each time we add a control point, a new spline curve must be computed, whereas for Bézier curves, we add the control points three at a time.

# 10.7.2 B-Splines and Basis

Instead of looking at the curve from the perspective of a single interval, we can gain additional insights by looking at the curve from the perspective of a single control point. Each control point contributes to the spline in four adjacent intervals. This property guarantees the locality of the spline; that is, if we change a single control property, we can affect the resulting curve in only four adjacent intervals. Consider the control point $p_i$. In the interval between $u = 0$ and $u = 1$, it is multiplied by the blending polynomial $b_i(u)$. It also contributes to the interval on the left through $q(u)$. In this interval, its contribution is $b_i(u + 1)$—we must shift the value of $u$ by 1 to the left for this interval.

The total contribution of a single control point can be written as $B_i(u)p_i$ where $B_i$ is the function

```
$$
B_i(u) = \begin{cases} 0 & u < i - 2, \\ b_0(u + 2) & i - 2 \le u < i - 1, \\ b_1(u + 1) & i - 1 \le u < i, \\ b_2(u) & i \le u < i + 1, \\ b_3(u - 1) & i + 1 \le u < i + 2, \\ 0 & u \ge i + 2. \end{cases}
$$
```

This function is pictured in Figure 10.25. Given a set of control points $p_0 \dots p_m$, we can write the entire spline with the single expression$^8$

```
$$
\mathbf{p}(u) = \sum_{i=1}^{m-1} B_i(u)\mathbf{p}_i.
$$
```

This expression shows that for the set of functions $B(u - i)$, each member is a shifted version of a single function, and the set forms a basis for all our cubic B-spline curves. Given a set of control points, we form a piecewise polynomial curve $p(u)$ over the whole interval as a linear combination of basis functions. Figure 10.26 shows the function and the contributions from the individual basis functions. The general theory of splines that we develop in Section 10.8 expands this view by allowing higher-degree polynomials in the intervals and by allowing different polynomials in different intervals.

# 10.7.3 Spline Surfaces

B-spline surfaces can be defined in a similar way. If we start with the B-spline blending functions, the surface patch is given by