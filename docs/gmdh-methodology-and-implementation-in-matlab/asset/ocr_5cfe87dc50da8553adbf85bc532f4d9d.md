# 3.2. The Damped Least Squares (Levenberg–Marquardt) Method

The Damped Least Squares method is a “iterative technique” that determines the “minimum of a multivariate function” and is represented as “the sum of squares of nonlinear functions in real amounts”. So far, this method has been seen as “standard technique for non-linear least-squares problems” and is likely a combination of “Gradient Descent” and the “Gauss-Newton” method while avoiding most problems of the pseudo-inverse’s singularity; when the running value is “far from the correct one”, the algorithm becomes “a gradient descent method”; it is slow, but guaranteed to converge and also, when the running value is “close to the correct solution”, it behaves like a “Gauss-Newton method” [22].

The Damped Least Squares method which is known by Levenberg–Marquardt method is first proposed by Levenberg in [20] and extended by Marquardt in [25]. Levenberg first suggested LM as a “damped GN method” in order to cover the GN weaknesses; of course, it is applicable when J becomes “rank deficient”. Later on Marquardt extended Levenberg concept by adding selections to the method so as to adjust the damping LM algorithm [29].

The objective is to “minimize the sum of the weighted residuals between the real value y(ti) and the curve-fit function ŷ(ti;p)”. The value wi is the measure for the error when y(ti) is measured. The weighting matrix W is diagonal with Wii = 1/wi^2.

Furthermore, the ∂ŷ/∂p is the “m × n Jacobian matrix” (noted as J, for the mean of simplicity) that demonstrates the “local sensitivity” of ŷ function to the variation of p. The perturbation h goes toward the “direction of steepest descent”.

The algorithm suggested by Levenberg updated the diagonal of the Jacobian by the damping parameter as [20]:

[J^T W J + λI] htm = J^T W (y - ŷ). (3.4)

And Marquardt [25] updated the Levenberg’s relationship by the following equation:

[J^T W J + λ diag(J^T W J)] htm = J^T W (y - ŷ). (3.5)