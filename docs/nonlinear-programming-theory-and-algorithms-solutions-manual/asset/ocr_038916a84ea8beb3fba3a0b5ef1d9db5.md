a. Since Problem P is a linearly constrained convex program, note that the KKT conditions are both necessary and sufficient for optimality. The KKT conditions for Problem P yield (with v unrestricted):

```
2x_1 - v = 0
2x_2 - v = 0
x_1 + x_2 = 4,
```

or that x_1 = x_2 = 2 and v = 4. Hence x = (2, 2)' solves Problem P.

b. Consider the following (penalty) problem:

PP: Minimize {F(x) = x_1^2 + x_2^2 + \mu(x_1 + x_2 - 4)^2}, where \mu > 0. For \mu = 10, we get

```
\nabla F(x) = \begin{bmatrix} 2x_1 + 20(x_1 + x_2 - 4) \\ 2x_2 + 20(x_1 + x_2 - 4) \end{bmatrix}
```

Starting with x^1 = (0, 0)' and using Fletcher and Reeves' conjugate gradient method, we get:

(i) y^1 = (0, 0)', d^1 = -\nabla F(y^1) = \begin{bmatrix} 80 \\ 80 \end{bmatrix}, and \lambda_1 is given by

```
minimize_{\lambda \ge 0} F(y^1 + \lambda d^1) = minimize_{\lambda \ge 0} [2(80\lambda)^2 + 10(160\lambda - 4)^2].
```

Hence \lambda_1 = 0.0249843, and y^2 = y^1 + \lambda_1 d^1 = \begin{bmatrix} 1.998744 \\ 1.998744 \end{bmatrix}.

(ii) Next, we compute d^2 = -\nabla F(y^2) + \alpha_1 d^1, where

\alpha_1 = \frac{\|\nabla F(y^2)\|^2}{\|\nabla F(y^1)\|^2}. Note that \nabla F(y^2) = \begin{bmatrix} 3.947248 \\ 3.947248 \end{bmatrix}, which

yields \alpha_1 = \frac{31.161532}{12800}. Thus,

```
d^2 = \begin{bmatrix} -3.947248 \\ -3.947248 \end{bmatrix} + \frac{31.161532}{12800} \begin{bmatrix} 80 \\ 80 \end{bmatrix}, i.e.,
```

d^2 = \begin{bmatrix} -3.75244885 \\ -3.75244885 \end{bmatrix}. We hence compute \lambda_2 by minimizing