# 3.37 \(\nabla f(x) = \begin{bmatrix} 4x_1 e^{2x_1^2 - x_2^2} & -3 \\ -2x_2 e^{2x_1^2 - x_2^2} & +5 \end{bmatrix}, \nabla f \begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 4e - 3 \\ -2e + 5 \end{bmatrix}\)

\(H(x) = 2e^{2x_1^2 - x_2^2} \begin{bmatrix} 8x_1^2 + 2 & -4x_1 x_2 \\ -4x_1 x_2 & 2x_2^2 - 1 \end{bmatrix}, H \begin{bmatrix} 1 \\ 1 \end{bmatrix} = 2e \begin{bmatrix} 10 & -4 \\ -4 & 1 \end{bmatrix}\)

with \(f \begin{bmatrix} 1 \\ 1 \end{bmatrix} = e + 2\).

Thus, the linear (first-order) approximation of \(f\) at \(\begin{bmatrix} 1 \\ 1 \end{bmatrix}\) is given by

\(f_1(x) \equiv (e + 2) + (x_1 - 1)(4e - 3) + (x_2 - 1)(-2e + 5),\)

and the second-order approximation of \(f\) at \(\begin{bmatrix} 1 \\ 1 \end{bmatrix}\) is given by

\(f_2(x) \equiv (e + 2) + (x_1 - 1)(4e - 3) + (x_2 - 1)(-2e + 5) + e[10(x_1 - 1)^2 - 8(x_1 - 1)(x_2 - 1) + (x_2 - 1)^2].\)

\(f_1\) is both convex and concave (since it is affine). The Hessian of \(f_2\) is given by \(H \begin{bmatrix} 1 \\ 1 \end{bmatrix}\), which is indefinite, and so \(f_2\) is neither convex nor concave.

# 3.39 The function \(f(x) = x'Ax\) can be represented in a more convenient form as \(f(x) = \frac{1}{2}x'(A + A')x\), where \((A + A')\) is symmetric. Hence, the Hessian matrix of \(f(x)\) is \(H = A + A'\). By the superdiagonalization procedure, we can readily verify that \(H = \begin{bmatrix} 4 & 3 & 4 \\ 3 & 6 & 3 \\ 4 & 3 & 2\theta \end{bmatrix}\). \(H\) is positive

semidefinite if and only if \(\theta \ge 2\), and is positive definite for \(\theta > 2\).

Therefore, if \(\theta > 2\), then \(f(x)\) is strictly convex. To examine the case when \(\theta = 2\), consider the following three points: \(x_1 = (1, 0, 0)\), \(x_2 = (0, 0, 1)\), and \(\bar{x} = \frac{1}{2}x_1 + \frac{1}{2}x_2\). As a result of direct substitution, we obtain \(f(x_1) = f(x_2) = 2\), and \(f(\bar{x}) = 2\). This shows that \(f(x)\) is not strictly convex (although it is still convex) when \(\theta = 2\).