```
Manipulate[
Plot[Sin[frequency*x + phase], {x, 0, 2 Pi}],
{frequency, 1, 5},
{phase, 1, 10}]
```

![](bbox=[0.135, 0.2, 0.625, 0.49])

Manipulate can be used to give parameters a list of discrete choices instead of a continuous range for their values. For example, the Sin command can be replaced by a new parameter called function, and then a list of choices can be given as the parameter specification for function.

> Since curly braces are used to denote lists, this will create a parameter specification with a nested list: the outermost list contains the parameter name and the specification, and the specification itself is a list that contains discrete choices—in this case, Sin, Cos and Tan—for the parameter to assume.

```
Manipulate[
Plot[function[frequency*x + phase], {x, 0, 2 Pi}],
{frequency, 1, 5},
{phase, 1, 10},
{function, {Sin, Cos, Tan}}]
```