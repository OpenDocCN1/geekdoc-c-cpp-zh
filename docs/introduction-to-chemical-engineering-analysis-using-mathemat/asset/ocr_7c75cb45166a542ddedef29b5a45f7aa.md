![](bbox=[0.246, 0.086, 0.773, 0.347])

![](bbox=[0.246, 0.352, 0.773, 0.626])

If we were to rotate this figure around the y-axis by 180 degrees (π radians), the result of the rotation would look exactly like the starting figure. We also notice the all-positive nature of the first two oscillations of this function. Once again at zero the function must be zero because Sin [ 0 ] = 0.

```
**Table[{x, Sin[Pi x^2]/Pi], {x, 0.6, 0.8, 0.015}]**
{{0.6, 0.288015}, {0.615, 0.295299}, {0.63, 0.301758}, {0.645, 0.307297}, {0.66, 0.311817},
{0.675, 0.315222}, {0.69, 0.317413}, {0.705, 0.318296}, {0.72, 0.317778}, {0.735, 0.315772},
{0.75, 0.312194}, {0.765, 0.306969}, {0.78, 0.30003}, {0.795, 0.29132}}
```

We see that the maximum of the first oscillation on the positive side of zero is in the region of x = 0.705. Let's place x before the Sin [ π x^2 ]. This will produce both amplitude and frequency modulation of the original Sine wave.