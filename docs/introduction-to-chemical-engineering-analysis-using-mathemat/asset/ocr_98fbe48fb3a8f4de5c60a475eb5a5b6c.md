```
Flatten[%]//Short(* Remove all curly brackets from the table that form subsets *)
```

```
Partition[%, 3];(* Partition the last set into groups of three values, triads *)
```

```
ListPlot3D[%](* Plot the points *)
```

```
({-6.28319, -6.28319, ({863}), 6.28319, -2.4492935982947064*^-16})
```

![](bbox=[0.25, 0.26, 0.75, 0.57])

This version of the plot looks even better and smoother and that is because we have gone up from 169/3 ~ 56 z points to 865/3 ~ 283 This took about 0.01 seconds to compute (this will vary). What if we ramp this up even further, much further, using increments of 0.025 Pi? We know what will make the surface smoother but how much longer will it take?

```
a = 1;(* Set parameter *)
```

```
b = 1;(* Set parameter *)
```

```
Table[{x//N, y//N, sincos[{a, b, x, y]}], {x, -2Pi, 2Pi, 0.025Pi], {y, -2Pi, 2Pi, 0.025Pi]};
```

```
(* Generate the table of >25000 sincos values *)
```