\(\hat{Y} = [a_0 + a_1 x_1^{(1)} + a_2 x_2^{(1)} + \cdots + a_{d-1} x_{d-1}^{(1)}, \dots, a_0 + a_1 x_1^{(n)} + a_2 x_2^{(n)} + \cdots + a_{d-1} x_{d-1}^{(n)}]\)

and \(Y = [y_1, y_2, \dots, y_n]\).

One can see that \(\hat{Y} = AX_0\), where

\(A = \begin{bmatrix} 1 & x_1^{(1)} & x_2^{(1)} & \cdots & x_{d-1}^{(1)} \\ 1 & x_1^{(2)} & x_2^{(2)} & \cdots & x_{d-1}^{(2)} \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & x_1^{(n)} & x_2^{(n)} & \cdots & x_{d-1}^{(n)} \end{bmatrix}\) and \(X_0 = \begin{bmatrix} a_0 \\ a_1 \\ a_2 \\ \vdots \\ a_{d-1} \end{bmatrix}\).

Hence, we are looking to find an \(X_0\) which minimizes the quantity \(|AX_0 - Y|\). But just as before, we are looking to find a best solution to an overdetermined system which we already know how to find, namely \(X_0 = (A^T A)^{-1} A^T Y\).

# Example 5.36 Consider the following set of data points:

\((1, 2, 1), (2, -1, 1), (-2, 1, 1), (-1, 1, -2), (1, 1, -2), (-2, -1, 1), (2, -1, -1), (-2, -1, -2)\).

We seek a best fitting plane to this set of data. To this end we construct

\(A = \begin{bmatrix} 1 & 1 & 2 \\ 1 & 2 & -1 \\ 1 & -2 & 1 \\ 1 & -1 & 1 \\ 1 & 1 & 1 \\ 1 & -2 & -1 \\ 1 & 2 & -1 \\ 1 & -2 & -1 \end{bmatrix}\) and \(Y = \begin{bmatrix} 1 \\ 1 \\ 1 \\ -2 \\ -2 \\ -1 \\ -1 \\ -2 \end{bmatrix}\).

Therefore,

\(\begin{bmatrix} a_0 \\ a_1 \\ a_2 \end{bmatrix} = (A^T A)^{-1} A^T \approx \begin{bmatrix} -0.3759 \\ 0.0271 \\ 0.0342 \end{bmatrix}\),

so that the equation of our plane is \(z = -0.3759 + 0.0271x + 0.0342y\). Figure 6.3 depicts the resulting best fitting plane to the data.