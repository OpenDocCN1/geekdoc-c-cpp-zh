![](bbox=[0.18, 0.07, 0.82, 0.47])

Figure 5.7 The plot of a linear system with its best solution in the \(xy\)-plane.

we have that

\(\text{colsp}(A) = \text{span}([1, 0, 1], [0, 1, -1]) = \{ [a, b, a-b] \mid a, b \in \mathbb{R} \}.\)

This corresponds to the plane \(z = x - y\) or \(x - y - z = 0\). Second,

\(AX_0 = \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix}.\)

Hence, \((1, 1, 0)\) is the point in the plane \(x - y - z = 0\) closest to \(B = (-1, 3, 2)\) (see Figure 5.8).

Just to reiterate, \(X_0\) is closest to a solution to \(AX = B\), since it minimizes the value of

\(|AX_0 - B| = |[1, 1, 0] - [-1, 3, 2]| = |[2, -2, -2]| = \sqrt{4 + 4 + 4} = 2\sqrt{3}.\)

# 5.9.2 Best Fitting Polynomial

In our next application of best approximation, we put forth a method for fitting a collection of points in \(\mathbb{R}^2\) with a polynomial. In general, given a collection of points