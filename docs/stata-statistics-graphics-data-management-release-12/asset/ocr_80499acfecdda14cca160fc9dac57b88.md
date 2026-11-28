The gf0 solution to this problem is

```
: void lnbeta0deno(todo, p, x, lnf, S, H)
> {
>     a = p(1)
>     b = p(2)
>     lnf = lngamma(ab) :- lngamma(a) :- lngamma(b) :+
>         (a-1)*xlog(x) :+ (b-1)*log(1-x)
> }
note:  argument todo unused
note:  argument S unused
note:  argument H unused

: S = optimize_init()
: optimize_init_evaluator(S, &lnbeta0deno())
: optimize_init_argumenttype(S, "gf0")
: optimize_init_params(S, (1,1))
: optimize_init_argument(S, 1, x)
     <-- important
: p = optimize(S)

Iteration 0:   f(p) =     0
Iteration 1:   f(p) =  5.7294728
Iteration 2:   f(p) =  5.7646641
Iteration 3:   f(p) =  5.7647122
Iteration 4:   f(p) =  5.7647122

: p
```

| 1 | 2 |
|---|---|
| 3.714209592 | 7.014926315 |

Note the following:

+   1. Rather than calling the returned value v, we called it lnf. You can name the arguments as you please.
+   
+   2. We arranged for an extra argument to be passed by coding optimize_init_argument(S, 1, x). The extra argument is the vector x, which we listed previously for you. In our function, we received the argument as x, but we could have used a different name, just as we used lnf rather than v.
+   
+   3. We set the evaluator type to "gf0".

This being a statistical problem, we should be interested not only in the estimates p but also in their variance. We can get this from the inverse of the negative Hessian, which is the observed information matrix:

```
: optimize_result_Vcoin(S)
[symmetric]
```

| 1 | 2 |
|---|---|
| 2.556301184 | |
| 4.498194785 | 9.716647065 |