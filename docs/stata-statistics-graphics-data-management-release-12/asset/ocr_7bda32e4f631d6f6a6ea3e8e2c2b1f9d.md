The query form of optimize_init_*() can be used before or after optimization performed by optimize().

# optimize_init_which()

```
void  optimize_init_which(S, {"max"|"min"})
string scalar  optimize_init_which(S)
```

optimize_init_which(S, which) specifies whether optimize() is to perform maximization or minimization. The default is maximization if you do not invoke this function.

optimize_init_which(S) returns "max" or "min" according to which is currently set.

# optimize_init_evaluator() and optimize_init_evaluatortype()

```
void optimize_init_evaluator(S, pointer(real function) scalar fptr)
void optimize_init_evaluatortype(S, evaluatortype)
pointer(real function) scalar  optimize_init_evaluator(S)
string scalar  optimize_init_evaluatortype(S)
```

optimize_init_evaluator(S, fptr) specifies the function to be called to evaluate f(p). Use of this function is required. If your function is named myfcn(), you code optimize_init_evaluator(S, &myfcn()).

optimize_init_evaluatortype(S, evaluatortype) specifies the capabilities of the function that has been set using optimize_init_evaluator(). Alternatives for evaluatortype are "d0", "d1", "d2", "d1debug", "d2debug", "gf0", "gf1", "gf2", "gf2debug", and "gf2debug". The default is "d0" if you do not invoke this function.

optimize_init_evaluator(S) returns a pointer to the function that has been set.

optimize_init_evaluatortype(S) returns the evaluatortype currently set.

# optimize_init_negH()

optimize_init_negH(S, {"off"|"on"}) sets whether the evaluator you have written returns H or -H, the Hessian or the negative of the Hessian, if it returns a Hessian at all. This is for backward compatibility with prior versions of Stata's ml command (see [R] ml). Modern evaluators return H. The default is "off".

# optimize_init_params()

```
void  optimize_init_params(S, real rowvector initialvalues)
real rowvector  optimize_init_params(S)
```

optimize_init_params(S, initialvalues) sets the values of p to be used at the start of the first iteration. Use of this function is required.

optimize_init_params(S) returns the initial values that will be (or were) used.