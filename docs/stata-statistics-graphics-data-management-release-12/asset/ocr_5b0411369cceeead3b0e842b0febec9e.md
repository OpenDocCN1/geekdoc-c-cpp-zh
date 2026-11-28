# Syntax of type lf* evaluators

```
lfopt(M, todo, b, f, S, H):
```

inputs:
M: problem definition
todo: real scalar containing 0, 1, or 2
b: coefficient vector

outputs:
fv: N x 1. N = # of observations
S: N x m, scores, m = # of equations (parameters)
H: K x K. Hessian, K = # of coefficients

# Notes:

+   1. The objective function is f() = colsum(fv).
+   2. Type lf* is a variation of type lf that allows the user to supply analytic derivatives. Although lf* could be used with an arbitrary function, it is intended for use when f() is a log-likelihood function and the log-likelihood values are summable over the observations.
+   3. For use with any technique except gn.
+   4. May be used with robust, clustering, and survey.
+   5. Always returns fv. returns S if todo >= 1, and returns H if todo = 2. For type lf0, todo will always be 0. For type lf1 and lf1debug, todo will be 0 or 1. For type lf2 and lf2debug, todo will be 0, 1, or 2.
+   6. Returns fv containing missing (fv = .) if evaluation is not possible.

# Syntax of type gf evaluators

```
gfeval(M, todo, b, f, S, H):
```

inputs:
M: problem definition
todo: real scalar containing 0, 1, or 2
b: coefficient vector

outputs:
fv: L x 1, values, L = # of independent elements
S: L x K, scores, K = # of coefficients
H: K x K. Hessian