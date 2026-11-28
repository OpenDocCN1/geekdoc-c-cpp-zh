# deriv()

```
(various) deriv(D, todo)
```

deriv(D, todo) invokes the derivative process. If something goes wrong, deriv() aborts with error.

+   deriv(D, 0) returns the function value without computing derivatives.
+   deriv(D, 1) returns the gradient vector; the Hessian matrix is not computed.
+   deriv(D, 2) returns the Hessian matrix; the gradient vector is also computed.

Before you can invoke deriv(), you must have defined your evaluator function, evaluator(), and you must have set the parameter values at which deriv() is to compute derivatives:

```
D = deriv_init()
deriv_init_evaluator(D, &evaluator())
deriv_init_params(D, ...)
```

The above assumes that your evaluator function is type d. If your evaluator function type is v (that is, it returns a column vector of values instead of a scalar value), you will also have coded

```
deriv_init_evaluatortype(D, "v")
```

and you may have coded other deriv_init_*() functions as well.

Once deriv() completes, you may use the deriv_result_*() functions. You may also continue to use the deriv_init_*() functions to access initial settings, and you may use them to change settings and recompute derivatives (that is, invoke deriv()) again if you wish.

# ._deriv()

```
real scalar _deriv(D, todo)
```

._deriv(D) performs the same actions as deriv(D) except that, rather than returning the requested derivatives, deriv() returns a real scalar and, rather than aborting if numerical issues arise, ._deriv() returns a nonzero value. deriv() returns 0 if all went well. The returned value is called an error code.

deriv() returns the requested result. It can work that way because the numerical derivative calculation must have gone well. Had it not, deriv() would have aborted execution.

._deriv() returns an error code. If it is 0, the numerical derivative calculation went well, and you can obtain the gradient vector by using deriv_result_gradient(). If things did not go well, you can use the error code to diagnose what went wrong and take the appropriate action.

Thus ._deriv(D) is an alternative to deriv(D). Both functions do the same thing. The difference is what happens when there are numerical difficulties.

deriv() and ._deriv() work around most numerical difficulties. For instance, the evaluator function you write is allowed to return v equal to missing if it cannot calculate the f() at p + d. If that happens while computing the derivative, deriv() and ._deriv() will search for a better d for taking the derivative, deriv(). However, cannot tolerate that happening at p (the parameter values you set using deriv_init_params()) because the function value must exist at the point when you want