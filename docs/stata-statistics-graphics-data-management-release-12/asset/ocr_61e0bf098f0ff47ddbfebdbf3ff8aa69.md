# deriv_result_scores() and _deriv_result_scores()

```
real matrix deriv_result_scores(D)
void _deriv_result_scores(D, S)
```

deriv_result_scores(D) returns the matrix of the scores evaluated at p. The matrix of scores can be summed over the columns to produce the gradient vector.

_deriv_result_scores(D, S) uses swap() (see [M-5] swap()) to interchange S with the scores matrix stored in D. This destroys the scores matrix stored in D.

These functions should be called only with type v evaluators.

# deriv_result_Jacobian() and _deriv_result_Jacobian()

```
real matrix deriv_result_Jacobian(D)
void _deriv_result_Jacobian(D, J)
```

deriv_result_Jacobian(D) returns the Jacobian matrix evaluated at p.

_deriv_result_Jacobian(D, J) uses swap() (see [M-5] swap()) to interchange J with the Jacobian matrix stored in D. This destroys the Jacobian matrix stored in D.

These functions should be called only with type t evaluators.

# deriv_result_Hessian() and _deriv_result_Hessian()

```
real matrix deriv_result_Hessian(D)
void _deriv_result_Hessian(D, H)
```

deriv_result_Hessian(D) returns the Hessian matrix evaluated at p.

_deriv_result_Hessian(D, H) uses swap() (see [M-5] swap()) to interchange H with the Hessian matrix stored in D. This destroys the Hessian matrix stored in D.

These functions should not be called with type t evaluators.

# deriv_result_h(), ...scale(), and ...delta()

```
real rowvector deriv_result.h(D)
real rowvector deriv_result.scale(D)
real rowvector deriv_result.delta(D)
```

deriv_result.h(D) returns the vector of h values that was used to compute the numerical derivatives.

deriv_result.scale(D) returns the vector of scale values that was used to compute the numerical derivatives.

deriv_result.delta(D) returns the vector of delta values used to compute the numerical derivatives.