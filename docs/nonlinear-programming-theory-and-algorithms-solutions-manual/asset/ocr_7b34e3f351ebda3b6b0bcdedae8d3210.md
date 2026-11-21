where \(\mu/2\) is the penalty parameter. Denoting \(F_\mu(x)\) as the objective function of Problem PP(\(\mu\)), we have that

```
\(\nabla F_\mu(x) = \begin{bmatrix} (4+9\mu)x_1 + 6\mu x_2 - \mu \max\{0, -x_1\} - [\sum a_j + 18\mu] \\ 6\mu x_1 + 4(1+\mu)x_2 - \mu \max\{0, -x_2\} - [\sum b_j + 12\mu] \end{bmatrix}\)
```

We start at \(x^1 = (0, 0)\) and apply the Fletcher and Reeves conjugate gradient method using \(\mu = 10\).

Iteration 1: We get \(\nabla F_\mu(x^1) = \begin{bmatrix} -177 \\ -127 \end{bmatrix}\), and so \(d^1 = \nabla F_\mu(x^1) = \begin{bmatrix} 177 \\ 127 \end{bmatrix}\). Performing a line search to Minimize \(\ge 0 \nabla F_\mu(x^1 + \lambda d^1)\), yields \(\lambda\) as a solution to \(\nabla F_\mu(x^1 + \lambda d^1)^T d^1 = 0\), i.e., \(\begin{pmatrix} 24258\lambda - 177 \\ 16208\lambda - 127 \end{pmatrix} \begin{bmatrix} 177 \\ 127 \end{bmatrix} = 0\), which yields \(\lambda = 0.0074712\), or \((x^1 + \lambda d^1) = \begin{bmatrix} 1.3224 \\ 0.9488 \end{bmatrix} = x^2\).

Iteration 2: We next compute \(\nabla F_\mu(x^2) = \begin{bmatrix} 4.2336 \\ -5.9088 \end{bmatrix}\). Hence, we compute

```
\(d^2 = -\nabla F_\mu(x^2) + \alpha_1 d^1\) where \(\alpha_1 = \frac{\|\nabla F_\mu(x^2)\|^2}{\|\nabla F_\mu(x^1)\|^2}\).
```

This yields \(\alpha_1 = 0.0011133\), with

```
\(d^2 = \begin{bmatrix} 4.2336 \\ 5.9088 \end{bmatrix} + 0.0011133 \begin{bmatrix} 177 \\ 127 \end{bmatrix} = \begin{bmatrix} -4.03655 \\ 6.0502 \end{bmatrix}\).
```

Performing a line search along \(d^2\) from \(x^2\), we effectively compute the optimal step length \(\lambda\) as a solution to \(\nabla F_\mu(x^2 + \lambda d^2)^T d^2 = 0\), i.e., so long as \(x^2 + \lambda d^2 \ge 0\), which yields \(\lambda = 0.24975\), thus