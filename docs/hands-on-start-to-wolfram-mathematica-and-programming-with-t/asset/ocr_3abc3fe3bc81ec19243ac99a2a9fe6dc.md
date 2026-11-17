```
Limit[f[x], x -> -1, Direction -> -1]
1
```

```
Limit[f[x], x -> -1, Direction -> 1]
-1
```

If the Limit command cannot compute a limit, it will return an output that matches the input.

```
Limit[x^a, a -> ∞]
Limit[x^a, a -> ∞]
```

For situations where a limit is assumed to exist, assumptions can be passed to the Limit command. This will give the command additional information to take into consideration when attempting to compute the limit. Adding the assumption that x > 1 allows a limit to be found for x^a as a approaches ∞.

```
Limit[x^a, a -> ∞, Assumptions -> x > 1]
∞
```

Different assumptions may change what the limit is or whether it even exists.

```
Limit[x^a, a -> ∞, Assumptions -> x == 1]
1
```

```
Limit[x^a, a -> ∞, Assumptions -> -1 < x < 0]
0
```

# Integration

There are two powerful commands used to take integrals in the Wolfram Language. Integrate can be used to compute definite and indefinite integrals, and NIntegrate can be used for numerical approximations of integrals.