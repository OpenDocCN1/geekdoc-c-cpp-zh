# Example of a type v evaluator

You have the following data:

| : x | 1 |
| --- | --- |
| 1 | .35 |
| 2 | .29 |
| 3 | .3 |
| 4 | .53 |
| 5 | .65 |
| 6 | .56 |
| 7 | .37 |
| 8 | .16 |
| 9 | .26 |
| 10 | .19 |

You believe that the data are the result of a beta distribution process, with fixed parameters alpha and beta, and you wish to compute the gradient vector and Hessian matrix associated with the log likelihood at some values of those parameters alpha and beta (a and b in what follows). The formula for the density of the beta distribution is

density(x) = \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} x^{a-1} (1-x)^{b-1}

In our type v solution to this problem, we compute the gradient and Hessian at a = 0.5 and b = 2.

```
: void lnbeta(todo, p, x, lnf)
> {
>     a = p[1]
>     b = p[2]
>     lnf = lngamma(a+b) :- lngamma(a) :- lngamma(b) :*
>         (a-1)*log(x) :+ (b-1)*log(1:-x)
> }
> 
> : D = deriv_init()
> : deriv_init_evaluator(D, &lnbeta(todo, v()))
> : deriv_init_evaluatortype(D, "v")
> : deriv_init_params(D, (0.5, 2))
> : deriv_init_argument(D, 1, x)      <- important
> : deriv(D, 2)
[symmetric]
        1          2
    +-----------------------------+
  1 |  -116.4988089  |
  2 |   8.724410052  -1.715062542  |
    +-----------------------------+

: deriv_result_gradient(D)
1
+-----------------------------+
1 |  15.12587465  -1.701917722  |
+-----------------------------+
```