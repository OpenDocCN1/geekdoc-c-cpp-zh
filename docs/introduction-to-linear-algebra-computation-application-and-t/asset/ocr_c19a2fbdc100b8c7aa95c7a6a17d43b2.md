$$\begin{bmatrix} 3 & 0 & 2 \\ 0 & 2 & 0 \\ 2 & 0 & 2 \end{bmatrix}^{-1} \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1/2 & 0 \\ -1 & 0 & 3/2 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \\ 2 \end{bmatrix} = \begin{bmatrix} -1 \\ 1 \\ 2 \end{bmatrix}$$

Therefore, the parabola we seek is \(y = -1 + x + 2x^2\) (see Figure 5.12).

![](bbox=[0.35, 0.2, 0.65, 0.43])

Figure 5.12 Fitting a parabola exactly to a set of points.

# 5.9.3 Linear Regression

In this subsection, our goal is to obtain the “best fit” of a set of data points in \(\mathbb{R}^n\) to a hyperplane. First, let’s establish our notation. Our data will be of the form \((x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}, y_i)\) for \(i = 1, 2, \dots, n\) and our hyperplane will be \(y = f(x_1, x_2, \dots, x_{d-1})\). Since \(f\) represents a hyperplane, we can be more specific, namely

\(y = a_0 + a_1 x_1 + a_2 x_2 + \cdots + a_{d-1} x_{d-1}.\)

For each data point \((x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}, y_i)\) as before define the error

\(e_i = f(x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}) - y_i.\)

In order to find the best fit, we wish to minimize the sum of the squares of these errors, i.e.

\(\sum_{i=1}^n e_i^2 = \sum_{i=1}^n [f(x_1^{(i)}, x_2^{(i)}, \dots, x_{d-1}^{(i)}) - y_i]^2 = \sum_{i=1}^n [a_0 + a_1 x_1^{(i)} + a_2 x_2^{(i)} + \cdots + a_{d-1} x_{d-1}^{(i)} - y_i]^2.\)

In other words, just as before, we are looking to minimize \(|\hat{Y} - Y|^2\) or equivalently \(|\hat{Y} - Y|\), where