
Define, for maximization,

```
C_ptol:   mreldif(b, b_prior) <= ptol
C_vtol:   reldif(v, v_prior) <= vtol
C_nrtol:  g * invsym(-H) * g' < nrtol
C_concave: -H is positive semidefinite
```

For minimization, think in terms of maximization of -f(j). Convergence is declared when

```
(C_ptol | C_vtol) & C_nrtol & C_concave
```

The above applies in cases of derivative-based optimization, which currently is all techniques except "nm" (Nelder-Mead). In the Nelder-Mead case, the criterion is

```
C_ptol:   mreldif(vertices of R) <= ptol
C_vtol:   reldif(R) <= vtol
```

where R is the minimum and maximum values on the simplex. Convergence is declared when C_ptol | C_vtol.

The values of ptol, vtol, and nrtol are set by the following functions:

- moptimize_init_conv_ptol(M, ptol) sets ptol. The default is 1e-6.
- moptimize_init_conv_vtol(M, vtol) sets vtol. The default is 1e-7.
- moptimize_init_conv_nrtol(M, nrtol) sets nrtol. The default is 1e-5.
- moptimize_init_conv_ignorentol(M, {"off"|"on"}) sets whether C_nrtol should always be treated as true, in which in effect removes the nrtol criterion from the convergence rule. The default is "off".

## Accessing results

Once you have successfully performed optimization, or you have successfully performed a single function evaluation, you may display results, post results to Stata, or access individual results.

To display results, use moptimize_result_display().

```
moptimize_result_display(M) displays estimation results. Standard errors are shown using the default vctype.
```

```
moptimize_result_display(M, vctype) displays estimation results. Standard errors are shown using the specified vctype.
```

Also there is a third syntax for use after results have been posted to Stata, which we will discuss below.

```
moptimize_result_display() without arguments (not even M) displays the estimation results currently posted in Stata.
```

vctype specifies how the variance-covariance matrix of the estimators (VCE) is to be calculated. Allowed values are

| vctype | Description |
|---|---|
| "" | use default for technique |
| "oim" | observed information matrix |
| "opg" | outer product of gradients |
| "robust" | Huber/White/sandwich estimator |
| "svy" | survey estimator; equivalent to robust |

The default vctype is oim except for technique bhhh, where it is opg. If survey, pweights, or clusters are used, the default becomes robust or svy.

As an aside: if you set moptimize_init_vctype() during initialization, that changes the default.

```
moptimize_init_vctype(M, vctype), vctype being a string scalar, resets the default vctype.
```

To post results to Stata, use moptimize_result_post().

moptimize_result_post(M) posts estimation results to Stata where they can be displayed with Mata function moptimize_result_post() (without arguments) or with Stata command ereturn display (see [P] ereturn). The posted VCE will be of the default vctype.

moptimize_result_post(M, vctype) does the same thing, except the VCE will be of the specified vctype.

The remaining moptimize_result*() functions simply return the requested result. It does not matter whether results have been posted or previously displayed.

moptimize_result_value(M) returns the real scalar value of the objective function.

moptimize_result_value0(M) returns the real scalar value of the objective function at the starting values.

moptimize_result_eq_coefs(M [, i]) returns the 1 × (ki + ci) coefficient rowvector for the ith equation. If i ≥ . or argument i is omitted, the 1 × K full set of coefficients is returned.

moptimize_result_coefs(M) returns the 1 × K full set of coefficients.

moptimize_result_colstripe(M [, i]) returns a (ki + ci) × 2 string matrix containing, for the ith equation, the equation names in the first column and the coefficient names in the second. If i ≥ . or argument i is omitted, the result is K × 2.

moptimize_result_scores(M) returns an N × M (evaluator types lf and lf*), or an N × K (evaluator type gf), or an L × K (evaluator type q) real matrix containing the observation-by-observation scores. For all other evaluator types, J(0,...,) is returned. For evaluator types lf and lf*, scores are defined as the derivative of the objective function with respect to the parameters. For evaluator type gf, scores are defined as the derivative of the objective function with respect to the coefficients. For evaluator type q, scores are defined as the derivatives of the L independent elements with respect to the coefficients.

moptimize_result_gradient(M [, i]) returns the 1 × (ki + ci) gradient rowvector for the ith equation. If i ≥ . or argument i is omitted, the 1 × K gradient corresponding to the full set of coefficients is returned. Gradient is defined as the derivative of the objective function with respect to the coefficients.

moptimize_result_Hessian(M[, i]) returns the (k+i)×(k+i) Hessian matrix for the ith equation. If i ≥ . or argument i is omitted, the K×K Hessian corresponding to the full set of coefficients is returned. The Hessian is defined as the second derivative of the objective function with respect to the coefficients.

moptimize_result_V(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated according to the default vctype. If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned.

moptimize_result_Vtype(M) returns a string scalar containing the default vctype.

moptimize_result_Vown(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated as the inverse of the negative Hessian matrix (the observed information matrix). If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned.

moptimize_result_Vopg(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated as the inverse of the outer product of the gradients. If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned. If moptimize_result_Vopg() is used with evaluator types other than lf, lf*, gf, or q, an appropriately dimensional matrix of zeros is returned.

moptimize_result_Vrobust(M[, i]) returns the appropriate (k+i)×(k+i) submatrix of the full variance matrix calculated via the sandwich estimator. If i ≥ . or argument i is omitted, the full K×K variance matrix corresponding to the full set of coefficients is returned. If moptimize_result_Vrobust() is used with evaluator types other than lf, lf*, gf, or q, an appropriately dimensional matrix of zeros is returned.

moptimize_result_iterations(M) returns a real scalar containing the number of iterations performed.

moptimize_result_converged(M) returns a real scalar containing 1 if convergence was achieved and 0 otherwise.

moptimize_result_iterationlog(M) returns a real colvector containing the values of the objective function at the end of each iteration. Up to the last 20 iterations are returned, one to a row.

moptimize_result_errorcode(M) returns the real scalar containing the error code from the most recently run optimization or function evaluation. The error code is 0 if there are no errors. This function is useful only after moptimize() or moptimize_evaluate() because the nonunderscore versions aborted with error if there were problems.

moptimize_result_errortext(M) returns a string scalar containing the error text corresponding to moptimize_result_errorcode().

moptimize_result_returncode(M) returns a real scalar containing the Stata return code corresponding to moptimize_result_errorcode().

The following error codes and their corresponding Stata return codes are for moptimize() only. To see other error codes and their corresponding Stata return codes, see [M-5] optimize().

| Error code | Return code | Error text |
| :--- | :--- | :--- |
| 400 | 1400 | could not find feasible values |
| 401 | 491 | Stata program evaluator returned an error |
| 402 | 198 | views are required when the evaluator is a Stata program |
| 403 | 198 | Stata program evaluators require a touse variable |

## Stata evaluators

The following function is useful only when your evaluator is a Stata program instead of a Mata function.

moptimize_ado_cleanup(M) removes all the global macros with the ML_ prefix. A temporary weight variable is also dropped if weights were specified.

## Advanced functions

These functions are not really advanced, they are just seldomly used.

moptimize_init_verbose(M, { "on" | "off" }) specifies whether error messages are to be displayed. The default is "on".

moptimize_init_evaluations(M, { "off" | "on" }) specifies whether the system is to count the number of times the evaluator is called. The default is "off".

moptimize_result_evaluations(M) returns a 1 × 3 real rowvector containing the number of times the evaluator was called, assuming moptimize_init_evaluations() was set on. Contents are the number of times called for the purposes of 1) calculating the objective function, 2) calculating the objective function and its first derivative, and 3) calculating the objective function and its first and second derivatives. If moptimize_init_evaluations() was set off, returned is (0,0,0).

## Syntax of evaluators

An evaluator is a program you write that calculates the value of the function being optimized and optionally calculates the function's first and second derivatives. The evaluator you write is called by the moptimize() functions.

There are five styles in which the evaluator can be written, known as types lf, d, lf*, gf, and q. evaluatortype, optionally specified in moptimize_init_evaluatortype(), specifies the style in which the evaluator is written. Allowed values are
