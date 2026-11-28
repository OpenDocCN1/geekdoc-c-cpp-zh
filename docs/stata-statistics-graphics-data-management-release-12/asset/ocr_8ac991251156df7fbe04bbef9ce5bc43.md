optimize\_init\_tracelevel(_S_, _tracelevel_) sets what is displayed in the iteration log. Allowed values of _tracelevel_ are

| tracelevel | To be displayed each iteration |
| :--- | :--- |
| "none" | nothing (suppress the log) |
| "value" | function value |
| "tolerance" | previous + convergence values |
| "step" | previous + stepping information |
| "paramdiffs" | previous + parameter relative differences |
| "params" | previous + parameter values |
| "gradient" | previous + gradient vector |
| "hessian" | previous + Hessian matrix |

The default is "value" if not reset.

optimize\_init\_tracelevel() returns the value of _tracelevel_ currently set.

```
optimize\_init\_trace\_dots(), ..., value(), ..., tol(), ..., step(), ..., paramdiffs(),
...params(), ..., gradient(), ..., Hessian()
```

optimize\_init\_trace\_dots(_S_, { "off" | "on" }) displays a dot each time your evaluator is called. The default is "off".

optimize\_init\_trace\_value(_S_, { "on" | "off" }) displays the function value at the start of each iteration. The default is "on".

optimize\_init\_trace\_tol(_S_, { "off" | "on" }) displays the value of the calculated result that is compared to the effective convergence criterion at the end of each iteration. The default is "off".

optimize\_init\_trace\_step(_S_, { "off" | "on" }) displays the steps within iteration. Listed are the value of objective function along with the word forward or backward. The default is "off".

optimize\_init\_trace\_paramdiffs(_S_, { "off" | "on" }) displays the parameter relative differences from the previous iteration that are greater than the parameter tolerance _ptol_. The default is "off".

optimize\_init\_trace\_params(_S_, { "off" | "on" }) displays the parameters at the start of each iteration. The default is "off".

optimize\_init\_trace\_gradient(_S_, { "off" | "on" }) displays the gradient vector at the start of each iteration. The default is "off".

optimize\_init\_trace\_Hessian(_S_, { "off" | "on" }) displays the Hessian matrix at the start of each iteration. The default is "off".

# optimize\_init\_evaluations()

optimize\_init\_evaluations(_S_, { "off" | "on" }) specifies whether the system is to count the number of times the evaluator is called. The default is "off".