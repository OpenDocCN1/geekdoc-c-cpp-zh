# optimize_init_constraints()

```
void  optimize_init_constraints(S, real matrix Cc)
real matrix  optimize_init_constraints(S)
```

nc linear constraints may be imposed on the np parameters in p according to Cp' = c, nc × np and nc × 1. For instance, if there are four parameters and you wish to impose the single constraint p1 = p2, then C = (1, -1, 0, 0) and c = (0). If you wish to add the constraint p4 = 2, then C = (1, -1, 0, 0, 0, 0, 0, 1) and c = (0, 2).

optimize_init_constraints(S, Cc) allows you to impose such constraints where Cc = (C, c). Use of this function is optional. If no constraints have been set, then Cc is 0 × (np + 1).

optimize_init_constraints(S) returns the current Cc matrix.

# optimize_init_verbose()

```
void  optimize_init_verbose(S, real scalar verbose)
real scalar  optimize_init_verbose(S)
```

optimize_init_verbose(S, verbose) sets whether error messages that arise during the execution of optimize() or _optimize() are to be displayed. verbose=1 means that they are; 0 means that they are not. The default is 1. Setting verbose to 0 is of interest only to users of _optimize(). If you wish to suppress all output code

```
optimize_init_verbose(S, 0)
optimize_init_tracelevel(S, "none")
```

optimize_init_verbose(S) returns the current value of verbose.

# optimize()

```
real rowvector  optimize(S)
```

optimize(S) invokes the optimization process and returns the resulting parameter vector. If something goes wrong, optimize() aborts with error.

Before you can invoke optimize(), you must have defined your evaluator function evaluator() and you must have set initial values:

```
S = optimize_init()
optimize_init_evaluator(S, &evaluator())
optimize_init_params(S, ...)
```

The above assumes that your evaluator function is d0. Often you will also have coded optimize_init_evaluatortype(S, "d0")

and you may have coded other optimize_init_*() functions as well.