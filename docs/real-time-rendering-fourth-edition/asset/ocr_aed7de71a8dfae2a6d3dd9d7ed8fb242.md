![](bbox=[0.11, 0.1, 0.88, 0.26])

Figure 17.15. Left: The \(\beta_3(t)\) basis function is shown as a fat black curve, which is constructed from two piecewise cubic functions (red and green). The green curve is used when \(|t| < 1\), the red curve when \(1 \le |t| < 2\), and the curve is zero elsewhere. Right: to create a curve segment using four control points, \(c_k, k \in \{i-1, i+1, i+1, i+2\}\), we will only obtain a curve between the i-coordinate of \(c_i\) and \(c_{i+1}\). The green curve is used when \(|t| < 1\), the red curve when \(1 \le |t| < 2\), and the curve is multiplied by the corresponding control point. Finally, all values are added together, which gives us a point on the curve. See Figure 17.16. [Illustration on the right after Ruijters et al. [1518]].

Here, we will follow the prescputation by Ruijters et al. [1518] and present the special case of a uniform cubic B-spline. The basis function, \(\beta_3(t)\), is stitched together by three pieces:

```
\(\beta_3(t) = \begin{cases} 0, & |t| \ge 2, \\ \frac{1}{6}(2 - |t|)^3, & 1 \le |t| < 2, \\ \frac{2}{3} - \frac{1}{2}t^2(2 - |t|), & |t| < 1. \end{cases}\) (17.25)
```

The construction of this basis function is shown on the left in Figure 17.15. This function has \(C^2\) continuity everywhere, which means that if several B-spline curve segments are stitched together, the composite curve will also be \(C^2\). A cubic curve has \(C^2\) continuity, and in general, a curve of degree \(n\) has \(C^{n-1}\) continuity. In general, the basis functions are created as follows. The \(\beta_0(t)\) is a "square" function, i.e., it is 1 if \(|t| < 0.5\), it is 0.5 if \(|t| = 0.5\), and it is 0 elsewhere. The next basis function, \(\beta_1(t)\) is created by integrating \(\beta_0(t)\), which gives us a tent function. The basis function after that is created by integrating \(\beta_1(t)\), which gives a smoother function, which is \(C^1\). This process is repeated to get \(C^2\), and so on.

How to evaluate a curve segment is illustrated on the right in Figure 17.15, and its formula is

```
\(s_3(i+\alpha) = w_0(\alpha)c_{i-1} + w_1(\alpha)c_i + w_2(\alpha)c_{i+1} + w_3(\alpha)c_{i+2}.\) (17.26)
```

Note that only four control points will be used at any time, and this means that the curve has local support, i.e., a limited number of control points is needed. The functions \(w_k(\alpha)\) are defined using \(\beta_3(\alpha)\) as

```
\(w_0(\alpha) = \beta_3(-\alpha - 1), w_1(\alpha) = \beta_3(-\alpha), w_2(\alpha) = \beta_3(1 - \alpha), w_3(\alpha) = \beta_3(2 - \alpha).\) (17.27)
```