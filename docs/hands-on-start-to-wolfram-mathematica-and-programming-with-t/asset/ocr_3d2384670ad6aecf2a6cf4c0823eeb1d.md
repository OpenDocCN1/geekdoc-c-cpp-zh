# Converting between Exact and Approximate Results

While exact results are useful, sometimes it can be desirable to receive an approximate result. One way to do that is to introduce a decimal place in the input, which will force Mathematica to return an approximate result. There is also a Wolfram Language command named N that can be used to approximate an exact quantity. To calculate an approximation of 1234/5678, just pass the fraction as an argument to the N command.

```
N[1234/5678]
0.21733
```

> Almost all Wolfram Language commands have names that are full English words. There are a few, however, that are used so often that they have abbreviated forms. N is one of them; some of the others are D, for differentiation, and Det, for the determinant.

The N command also accepts an optional second parameter, which specifies the desired number of digits of precision to be returned by the approximation.

```
N[1234/5678, 100]
0.21733004579077139837971116590348714336033814723494188094399436421275096'
86509334272631208171891511095
```

Sometimes a user may not know that approximate results are desirable until a result is received. In those cases, the shorthand for the last output, %, can be quite handy. This shorthand is a quick way to reference the previous output.

```
∫₀¹ Sin[x] dx
1 - Cos[1]
N[%]
0.459698
```