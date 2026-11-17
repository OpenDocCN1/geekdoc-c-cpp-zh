The results returned by D may not be in the simplest possible form, so if a simpler form is suspected, simplification commands like Simplify can be used to check for one.

```
D[Sin[x]^10, {x, 4}]
5040 Cos[x]^4 Sin[x]^6 - 4680 Cos[x]^2 Sin[x]^8 + 280 Sin[x]^10
```

```
Simplify[%]
10 (141 + 238 Cos[2 x] + 125 Cos[4 x]) Sin[x]^6
```

Derivatives of purely symbolic forms can be taken as well, which can be useful for formal discussions on the topic. Here, the first derivative of the expression x g(x) is taken; this is possible even though the symbol g[x] is undefined.

```
D[x g[x], x]
g[x] + x g'[x]
```

Just like previous examples, a multiple derivative can be taken.

```
D[x g[x], {x, 2}]
2 g'[x] + x g''[x]
```

Once the formal idea is understood, rule replacement techniques can be used to substitute specific functions into the results.

```
D[e[x^2] g["x", x] /. g -> Sin]
-2 x Cos[x^2] Sin[x] - Cos[x] Sin[x^2]
```

# Limits

Limits can be found using the Limit command: as its input, it takes an expression and a variable with a value to approach, and it outputs the limiting value. The second argument is entered as a rule of the form variable -> value. For example, to take the limit of 1/x as x approaches 1, use the following command.