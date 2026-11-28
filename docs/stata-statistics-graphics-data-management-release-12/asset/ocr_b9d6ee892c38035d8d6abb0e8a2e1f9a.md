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

The remaining moptimize_result=*() functions simply return the requested result. It does not matter whether results have been posted or previously displayed.

moptimize_result_value(M) returns the real scalar value of the objective function.

moptimize_result_value0(M) returns the real scalar value of the objective function at the starting values.

moptimize_result_eq_coefs(M [, i]) returns the 1 × (ki + ci) coefficient rowvector for the ith equation. If i ≥ . or argument i is omitted, the 1 × K full set of coefficients is returned.

moptimize_result_coefs(M) returns the 1 × K full set of coefficients.

moptimize_result_colstripe(M [, i]) returns a (ki + ci) × 2 string matrix containing, for the ith equation, the equation names in the first column and the coefficient names in the second. If i ≥ . or argument i is omitted, the result is K × 2.

moptimize_result_scores(M) returns an N × M (evaluator types lf and lf*), or an N × K (evaluator type gf), or an L × K (evaluator type q) real matrix containing the observation-by-observation scores. For all other evaluator types, J(0,...,) is returned. For evaluator types lf and lf*, scores are defined as the derivative of the objective function with respect to the parameters. For evaluator type gf, scores are defined as the derivative of the objective function with respect to the coefficients. For evaluator type q, scores are defined as the derivatives of the L independent elements with respect to the coefficients.

moptimize_result_gradient(M [, i]) returns the 1 × (ki + ci) gradient rowvector for the ith equation. If i ≥ . or argument i is omitted, the 1 × K gradient corresponding to the full set