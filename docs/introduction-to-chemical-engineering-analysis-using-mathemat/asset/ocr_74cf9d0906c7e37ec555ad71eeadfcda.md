that involves a sum on the right-hand side, such as:

```
\frac{dg[x]}{dx} = C1 + C2g[x]
```

This is also separable:

```
\frac{dg[x]}{C1 + C2g[x]} = dx
```

This is amenable to the techniques we have just used for the simpler equation, except that now that we know what we are doing we will combine the steps including the verification. First, we clear all variables and parameters. Then we set up the two integrals and let them be equal:

```
Clear[C1, C2, g, go, x1, x2]
```

```
Integrate[1/(C1 + C2g[x]), {g[x], g[x1], g[x2]}],
```

```
GenerateConditions -> False]== \int_{x1}^{x2} dx
```

```
(-Log[C1 + C2g[x1]] + Log[C1 + C2g[x2]]) / C2 == -x1 + x2
```

Next, we use Solve to rearrange the solution for g[ x2 ], subject to the initial and final conditions as specified:

```
Solve[ (-Log[C1 + C2g[x1]] + Log[C1 + C2g[x2]]) / C2 == -x1 + x2,
```

```
g[x2]/.{g[x1] -> go, x1 -> 0, x2 -> x}
```

```
{{ {g[x] -> ConditionalExpression[ (-C1 + e^(C2*(C1+C2*go)) / C2, -pi < Im[C2*x + Log[C1 + C2*go]] <= pi] } } }
```

We take the expression from this last result and assign it to the function g[x]:

```
g[x_]:=Evaluate[g[x]/.%]
```

```
(* Assign result from the last line (%) to g[x] *)
```

```
(* See g[x] *)
```

```
g[x]
```

```
{{ ConditionalExpression[ (-C1 + e^(C2*(C1+C2*go)) / C2, -pi < Im[C2*x + Log[C1 + C2*go]] <= pi] ] }}
```

Lastly, we put g[x] back into the original equation to determine if the solution was correct: