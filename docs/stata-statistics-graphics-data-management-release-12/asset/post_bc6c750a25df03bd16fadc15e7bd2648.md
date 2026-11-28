
moptimize_init_search_repeat(M, nr) controls how many times random values are tried if the random method is turned on. The default is 10.

moptimize_init_search_bounds(M, l, minmax) specifies the bounds for the random search. minmax is a 1 x 2 real row vector containing the minimum and maximum values for the ith parameter (equation). The default is (., .), meaning no lower and no upper bounds.

moptimize_init_search_rescale(M, {"on"|"off"}) determines whether rescaling is attempted. The default is "on". Rescaling is a deterministic (not random) method. It also usually improves initial values, and usually reduces the number of subsequent iterations required by the optimization technique.

## Performing one evaluation of the objective function

moptimize_evaluate(M) and _moptimize_evaluate(M) perform one evaluation of the function evaluated at the initial values. Results can be accessed by using moptimize_result(*()), including first- and second-derivative-based results.

moptimize_evaluate() and _moptimize_evaluate() do the same thing, differing only in that moptimize_evaluate() aborts with a nonzero return code if things go badly, whereas _moptimize_evaluate() returns the real scalar error code. An infeasible initial value is an error.

The evaluation is performed at the initial values, not the starting values, and this is true even if search is turned on. If you want to perform an evaluation at the starting values, then perform optimization with maxiter set to 0.

## Performing optimization of the objective function

moptimize(M) and _moptimize(M) perform optimization. Both routines do the same thing: they differ only in their behavior when things go badly. moptimize() returns nothing and aborts with error. _moptimize() returns a real scalar error code. moptimize() is best for interactive use and often adequate for use in programs that do not want to consider the possibility that optimization might fail.

The optimization process is as follows:

- 1. The initial values are used to create starting values. The value of the function at the starting values is calculated. If that results in a missing value, the starting values are declared infeasible. moptimize() aborts with return code 430; _moptimize() returns a nonzero error code, which maps to 430 via moptimize_result_returncode(). This step is called iteration 0.

- 2. The starting values are passed to the technique to produce better values. Usually this involves the technique calculating first and second derivatives, numerically or analytically, and then stepping multiple times in the appropriate direction, but techniques can vary on this. In general, the technique performs what it calls one iteration, the result of which is to produce better values. Those new values then become the starting values and the process repeats.

An iteration is said to fail if the new coefficient vector is infeasible (results in a missing value). Then attempts are made to recover and, if those attempts are successful, optimization continues. If they fail, moptimize() aborts with error and _moptimize() returns a nonzero error code.

Other problems may arise, such as singular Hessians or the inability to find better values. Various fix-ups are made and optimization continues. These are not failures.

This step is called iterations 1, 2, and so on.

- 3. Step 2 continues either until the process converges or until the maximum number of iterations (`maxiter`) is exceeded. Stopping due to `maxiter` is not considered an error. Upon completion, programmers should check `moptimize_result_converged()`.

If optimization succeeds, which is to say, if `moptimize()` does not abort or `_moptimize()` returns 0, you can use the `moptimize_result_*()` functions to access results.

## Tracing optimization

moptimize() and _moptimize() will produce output like

```
Iteration 0:   f(p) = ..........
Iteration 1:   f(p) = ..........
```

You can change the _f_(_p_) to be "log likelihood" or whatever else you want. You can also change "Iteration".

moptimize_init_iterid(_M_, _id_) sets the string to be used to label the iterations in the iteration log. _id_ is a string scalar. The default is "Iteration".

moptimize_init_valueid(_M_, _id_) sets the string to be used to label the objective function value in the iteration log. _id_ is a string scalar. The default is "f(p)".

Additional results can be displayed during optimization, which can be useful when you are debugging your evaluator. This is called tracing the execution.

moptimize_init_tracelevel(_M_, _tracelevel_) specifies the output to be displayed during the optimization process. Allowed values are

| tracelevel | To be displayed each iteration |
|---|---|
| "none" | nothing |
| "value" | function value |
| "tolerance" | previous + convergence values |
| "step" | previous + stepping information |
| "coefdiffs" | previous + parameter relative differences |
| "parmdiffs" | same as "coefdiffs" |
| "coefs" | previous + parameter values |
| "params" | same as "coefs" |
| "gradient" | previous + gradient vector |
| "hessian" | previous + Hessian matrix |

The default is "value".

Setting `tracelevel` is a shortcut. The other trace functions allow you to turn on and off individual features. In what follows, the documented defaults are the defaults when `tracelevel` is "value".

moptimize_init_trace_ado(_M_, {"off"|"on"}) traces the execution of evaluators written as ado-files. This topic is not discussed in this manual entry. The default is "off".

moptimize_init_trace_dots(M, { "off"|"on" }) displays a dot each time your evaluator is called. The default is "off".

moptimize_init_trace_value(M, { "on"|"off" }) displays the function value at the start of each iteration. The default is "on".

moptimize_init_trace_tol(M, { "off"|"on" }) displays the value of the calculated result that is compared with the effective convergence criterion at the end of each iteration. The default is "off".

moptimize_init_trace_step(M, { "off"|"on" }) displays the steps within iteration. Listed are the value of objective function along with the word forward or backward. The default is "off".

moptimize_init_trace_coeffdiffs(M, { "off"|"on" }) displays the coefficient relative differences from the previous iteration that are greater than the coefficient tolerance ptol. The default is "off".

moptimize_init_trace_coefs(M, { "off"|"on" }) displays the coefficients at the start of each iteration. The default is "off".

moptimize_init_trace_gradient(M, { "off"|"on" }) displays the gradient vector at the start of each iteration. The default is "off".

moptimize_init_trace_Hessian(M, { "off"|"on" }) displays the Hessian matrix at the start of each iteration. The default is "off".

## Specifying convergence criteria

Convergence is based on several rules controlled by four parameters: maxiter, ptol, vtol, and nrtol. The first rule is not a convergence rule, but a stopping rule, and it is controlled by maxiter.

moptimize_init_conv_maxiter(M, maxiter) specifies the maximum number of iterations. If this number is exceeded, optimization stops and results are posted where they are accessible by using the moptimize_result.*() functions, just as if convergence had been achieved. moptimize_result.converged(), however, is set to 0 rather than 1. The default maxiter is Stata's c(maxiter), which is usually 16,000.

moptimize_init_conv_warning(M, { "on"|"off" }) specifies whether the warning message "convergence not achieved" is to be displayed when this stopping rule is invoked. The default is "on".

Usually, convergence occurs before the stopping rule comes into effect. The convergence criterion is a function of three real scalar values: ptol, vtol, and nrtol. Let

- b = full set of coefficients
- b_prior = value of b from prior iteration
- v = value of objective function
- v_prior = value of v from prior iteration
- g = gradient vector from this iteration
- H = Hessian matrix from this iteration
