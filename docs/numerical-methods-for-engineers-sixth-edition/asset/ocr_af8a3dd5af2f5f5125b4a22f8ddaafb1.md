![](bbox=[0.44, 0.06, 0.83, 0.34])

**FIGURE 14.12** When the starting point is close to the optimal point, following the gradient can be inefficient. Newton methods attempt to search along a direct path to the optimum (solid line).

Thus,

\(\nabla f = \nabla f(\mathbf{x}_k) + H_k(\mathbf{x} - \mathbf{x}_k) = 0\)

If H is nonsingular,

\(\mathbf{x}_{k+1} = \mathbf{x}_k - H_k^{-1} \nabla f\) (14.14)

which can be shown to converge quadratically near the optimum. This method again performs better than the steepest ascent method (see Fig. 14.12). However, note that the method requires both the computation of second derivatives and matrix inversion at each iteration. Thus, the method is not very useful in practice for functions with large numbers of variables. Furthermore, Newton's method may not converge if the starting point is not close to the optimum.

**Marquardt Method.** We know that the method of steepest ascent increases the function value even if the starting point is far from an optimum. On the other hand, we have just described Newton's method, which converges rapidly near the maximum. *Marquardt's method* uses the steepest descent method when x is far from x*, and Newton's method when x closes in on an optimum. This is accomplished by modifying the diagonal of the Hessian in Eq. (14.14).

\(\tilde{H}_k = H_k + \alpha_k I\)

where \(\alpha_k\) is a positive constant and \(I\) is the identity matrix. At the start of the procedure, \(\alpha_k\) is assumed to be large and

\(\tilde{H}_k^{-1} \approx \frac{1}{\alpha_k} I\)