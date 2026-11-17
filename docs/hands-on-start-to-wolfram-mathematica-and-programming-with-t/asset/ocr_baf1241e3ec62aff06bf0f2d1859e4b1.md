As an example, first set the value of `x` to be 5.

```
x = 5
```

```
5
```

Now define a function that squares its argument.

```
f[x_] := x^2
```

```
f[10]
```

```
100
```

The variable `x`, which is currently defined as having the value 5, is treated differently than the pattern `x_`. In this case there was no need to use `Module` to "protect" the function definition from being corrupted by an existing definition for `x`.

The symbol `f`, on the other hand, now has a specific definition: a delayed assignment that can be used to evaluate the function for a particular value or list of values. This means that the symbol `f` will need to be cleared if `f` is used elsewhere in a notebook or Mathematica session as a global variable.

```
?f
```

```
Global`f`
```

```
f[x_] := x^2
```

```
Clear[f, x]
```

Undefined symbols do not have any definitions.

```
?f
```

```
Global`f`
```

```
?x
```

```
Global`x`
```