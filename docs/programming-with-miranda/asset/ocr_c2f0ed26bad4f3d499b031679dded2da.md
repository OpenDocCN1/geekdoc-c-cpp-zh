```
Miranda 3 ^ 3
27
```

```
Miranda 4.0 ^ -1
0.25
```

```
Miranda days div 7
52
```

where days has already been been defined as having the value 365.

Notice, that the fractional number divide operator, /, allows integers and fractional numbers to mix but that the div operator expects both of its operands to be integers:

```
Miranda 365 div 7.0
program error: fractional number where integer expected (div)
```

# Negative numbers

It is possible to denote negative numbers by prefixing them with a minus sign: -. For example:

```
x = -33
```

However, the - character is actually a built-in prefix operator that takes a single argument and negates the value:

```
Miranda - (-33.0)
33.0
```

```
Miranda - (- (33.0))
33.0
```

```
Miranda -x
33
```

The last of the above examples shows that there need not be a space between the - and a name.

The fact that - can be used in this prefix manner is important, as illustrated by the following session which uses the built-in function abs (which takes a positive or negative number, and returns its absolute or unsigned, value):

```
Miranda abs -33
type error in expression
cannot unify num->num with num
```