```
: optimize(M)
        initial:       f(p) = -1e+07   (could not be evaluated)
        feasible:      f(p) = -122864.706
        rescale:       f(p) = -243.04355
        rescale eq:    f(p) = -236.58999
        Iteration 0:   f(p) = -236.58999  (not concave)
        Iteration 1:   f(p) = -227.46719
        Iteration 2:   f(p) = -208.62547  (backed up)
        Iteration 3:   f(p) = -194.42006
        Iteration 4:   f(p) = -194.20252
        Iteration 5:   f(p) = -194.18313
        Iteration 6:   f(p) = -194.18306
        Iteration 7:   f(p) = -194.18306
: moptimize_result_display(M)
```

| mpg | Coef. | Std. Err. | z | P>|z| | [95% Conf. Interval] |
|---|---|---|---|---|---|
| eq1 | | | | | |
| weight | -.0058979 | .0006241 | -10.58 | 0.000 | -.007111 | -.0036847 |
| foreign | -1.650029 | 1.053985 | -1.57 | 0.117 | -3.715748 | .4156903 |
| _cons | 41.6797 | 2.121197 | 19.65 | 0.000 | 37.52223 | 46.83717 |
| eq2 | | | | | |
| _cons | 11.13746 | 1.830987 | 6.08 | 0.000 | 7.546789 | 14.72613 |

# The type II evaluator

Let's now interpret the code we wrote, which was

```
: function linregeval(transmorphic M, real rowvector b,
> real colvector lnf)
{
    real colvector p1, p2
    real colvector y1
    p1 = optimize_util_xb(M, b, 1)
    p2 = optimize_util_xb(M, b, 2)
    y1 = moptimize_util_depvar(M, 1)
    lnf = ln(normalden(y1:-p1, 0, sqrt(p2)))
}
: M = moptimize_init()
: moptimize_init_evaluator(M, &linregeval())
: moptimize_init_depvar(M, 1, "mpg")
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
: moptimize_init_eq_indepvars(M, 2, "")
: moptimize(M)
: moptimize_result_display(M)
```

We first defined the function to evaluate our likelihood function—we named the function linregeval(). The name was of our choosing. After that, we began an optimization problem by typing M = moptimize_init(), described the problem with moptimize.init.*() functions, performed the optimization by typing moptimize(), and displayed results by using moptimize_result_display().