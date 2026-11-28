of coefficients is returned. Gradient is defined as the derivative of the objective function with respect to the coefficients.

moptimize_result_Hessian(M[, i]) returns the (k+i)×(k+i) Hessian matrix for the ith equation. If i ≥ . or argument i is omitted, the K×K Hessian corresponding to the full set of coefficients is returned. The Hessian is defined as the second derivative of the objective function with respect to the coefficients.

moptimize_result_V(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated according to the default veetype. If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned.

moptimize_result_Vtype(M) returns a string scalar containing the default veetype.

moptimize_result_Vown(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated as the inverse of the negative Hessian matrix (the observed information matrix). If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned.

moptimize_result_Vopg(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated as the inverse of the outer product of the gradients. If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned. If moptimize_result_Vopg() is used with evaluator types other than lf, lf*, gf, or q, an approximately dimensional matrix of zeros is returned.

moptimize_result_Vrobust(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated via the sandwich estimator. If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned. If moptimize_result_Vrobust() is used with evaluator types other than lf, lf*, gf, or q, an approximately dimensional matrix of zeros is returned.

moptimize_result_iterations(M) returns a real scalar containing the number of iterations performed.

moptimize_result_converged(M) returns a real scalar containing 1 if convergence was achieved and 0 otherwise.

moptimize_result_iterationlog(M) returns a real colvector containing the values of the objective function at the end of each iteration. Up to the last 20 iterations are returned, one to a row.

moptimize_result_errorcode(M) returns the real scalar containing the error code from the most recently run optimization or function evaluation. The error code is 0 if there are no errors. This function is useful only after moptimize() or moptimize_evaluate() because the nonunderscore versions aborted with error if there were problems.

moptimize_result_errortext(M) returns a string scalar containing the error text corresponding to moptimize_result_errorcode().

moptimize_result_returncode(M) returns a real scalar containing the Stata return code corresponding to moptimize_result_errorcode().