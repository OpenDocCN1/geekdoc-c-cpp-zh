```
NDSolveValue[{y'[x] == x^2 Sin[x], y[1] == 1}, y, {x, 0, 10}]
```

![](bbox=[0.155, 0.155, 0.63, 0.205])

NDSolveValue returns results as InterpolatingFunction objects. These are approximating functions and can be used like other functions once they are extracted from the rule list.

```
nSoln = NDSolveValue[{y'[x] == x^2 Sin[x], y[1] == 1}, y, {x, 0, 10}]
```

![](bbox=[0.155, 0.345, 0.63, 0.395])

Now the solution is stored in the variable nSoln and can be used with other Wolfram Language commands. It can be evaluated at a particular value, like a mathematical function.

```
nSoln[5]
```

-17.3367

It can be visualized by using a plotting command.

```
Plot[nSoln[x], {x, 0, 10}]
```

![](bbox=[0.155, 0.62, 0.52, 0.78])