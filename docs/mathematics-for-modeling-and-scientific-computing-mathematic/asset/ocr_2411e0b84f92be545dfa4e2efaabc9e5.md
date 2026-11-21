In this statement, \(\delta b\) is interpreted as the uncertainty, the errors in the data \(b\). We evaluate the resulting relative error \(\frac{\|dx\|}{\|x\|}\) in the solution of the linear system defined by the matrix \(A\). As \(\text{cond}(A) \ge 1\), these errors can always be amplified. A “well-conditioned” matrix thus has a condition number close to 1 (but unfortunately greater than 1). The following example, proposed in [LAS 04], is especially striking

```
A = \begin{pmatrix} 10 & 7 & 8 & 7 \\ 7 & 5 & 6 & 5 \\ 8 & 6 & 10 & 9 \\ 7 & 5 & 9 & 10 \end{pmatrix}
```

With \(b = (32, 23, 33, 31)\), we find \(x = (1, 1, 1, 1)\). With \(\delta b = (0.01, -0.01, 0.01, -0.01)\), we find \(\delta x = (0.82, -1.36, 0.35, -0.21)\). In this case, \(|\delta b|/|b| \simeq 3.10^{-3}\), but \(|\delta x|/|x| \simeq 0.8\): the relative error in the data is multiplied by 2400. A statement can be made of the same nature with respect to perturbations in the coefficients of the matrix \(A\) itself. Indeed, if we have, on the one hand, \(Ax = b\) and, on the other hand, \((A + \delta A)(x + \delta x) = b\), then \(\delta A(x + \delta x) = -A\delta x\), i.e. \(\delta x = -A^{-1}\delta A(x + \delta x)\). It immediately follows that

```
\frac{|\delta x|}{|x + \delta x|} \le \text{cond}(A) \frac{\|\delta A\|}{\|A\|}.
```

Poor evaluation of the data, or sometimes even the structure of the problem, thus has important practical consequences. There exist numerical techniques, called “preconditioning”, for improving the condition numbers of matrices. One way to understand the difficulty is to interpret it in terms of the spectral distribution.

THEOREM A.1.1.- The condition number of an invertible matrix \(A\) relative to the Euclidean norm is given by the ratio of the extreme singular values of \(A\)

```
\text{cond}(A) = \sqrt{\frac{\Sigma}{\sigma}}
```

where \(\sigma\) and \(\Sigma\) are the smallest and greatest eigenvalues of \(A^t A\). In the specific case that \(A\) is symmetric \(\text{cond}(A) = \frac{\lambda}{\Lambda}\) with \(\Lambda = \max\{|\mu|, \mu \text{ eigenvalue of } A\}\), \(\lambda = \min\{|\mu|, \mu \text{ eigenvalue of } A\}\).

PROOF.- We simply note that, for the Euclidean norm,

```
\|A\|^2 = \sup \left\{ \frac{(Ax|Ax)}{(x|x)}, x \neq 0 \right\} = \sup \left\{ \frac{(A^t Ax|x)}{(x|x)}, x \neq 0 \right\}.
```

As \(A^t A\) is symmetric, it is diagonalizable on an orthogonal basis, and its eigenvalues \(\mu_1, \dots, \mu_N\) are positive since \((A^t Ax|x) = |Ax|^2 \ge 0\). We use \(P\) to