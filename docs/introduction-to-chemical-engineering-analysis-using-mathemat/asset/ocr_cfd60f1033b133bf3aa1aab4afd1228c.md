What we find is that the numerical solution is presented in the form of an Interpolation function, which is valid over the range of integration. This is much cleaner than having a table or list of values. To use the interpolated function we must assign it a function name and then we can apply it and explore the numerical solution's behavior. To do this we use a command structure that we have utilized before; it looks like this:

```
nyb[x_]:=Evaluate[y[x]/.soln]
```

```
(* This command assigns a new function to the interpolating function *)
```

What this says in simple terms is to assign to ny2[x] the interpolating function y[x] found in the solution called y2. This function can now be plotted:

```
Plot[nyb[x], {x, 0, 10}]
```

```
(* Plot the interpolating function *)
```

![](bbox=[0.19, 0.43, 0.76, 0.73])

This looks identical to the plot we had before based upon the analytical solution. If we need to have a table of values for the function we can get this as follows:

```
Table[{x, nyb[x]}, {x, 0, 10, .5}]//TableForm
```