Similarly for y, a formula for the present example could be developed as

y = y_1 + (y_2 - y_1)r = 1 + (3 - 1)r = 1 + 2r

The following Excel VBA macrocode uses the VBA random number function Rnd, to generate (x, y) pairs. These are then substituted into Eq. (E14.1.1). The maximum value from among these random trials is stored in the variable maxf, and the corresponding x and y values in maxx and maxy, respectively.

```
maxf = -1E9
For j = 1 To n
  x = -2 + 4 * Rnd
  y = 1 + 2 * Rnd
  fn = y - x - 2 * x ^ 2 - 2 * x * y - y ^ 2
  If fn > maxf Then
    maxf = fn
    maxx = x
    maxy = y
  End If
Next j
```

A number of iterations yields

| Iterations | x | y | f(x, y) |
|---|---|---|---|
| 1000 | -0.9886 | 1.4282 | 1.2462 |
| 2000 | -1.0040 | 1.4724 | 1.2490 |
| 3000 | -1.0040 | 1.4724 | 1.2490 |
| 4000 | -1.0040 | 1.4724 | 1.2490 |
| 5000 | -1.0040 | 1.4724 | 1.2490 |
| 6000 | -0.9837 | 1.4936 | 1.2496 |
| 7000 | -0.9960 | 1.5097 | 1.2498 |
| 8000 | -0.9960 | 1.5079 | 1.2498 |
| 9000 | -0.9960 | 1.5079 | 1.2498 |
| 10000 | -0.9978 | 1.5039 | 1.2500 |

The results indicate that the technique homes in on the true maximum.

This simple brute force approach works even for discontinuous and nondifferentiable functions. Furthermore, it always finds the global optimum rather than a local optimum. Its major shortcoming is that as the number of independent variables grows, the implementation effort required can become onerous. In addition, it is not efficient because it takes no account of the behavior of the underlying function. The remainder of the approaches described in this chapter do take function behavior into account as well as the results of previous trials to improve the speed of convergence. Thus, although the random search can certainly prove useful in specific problem contexts, the following methods have more general utility and almost always lead to more efficient convergence.