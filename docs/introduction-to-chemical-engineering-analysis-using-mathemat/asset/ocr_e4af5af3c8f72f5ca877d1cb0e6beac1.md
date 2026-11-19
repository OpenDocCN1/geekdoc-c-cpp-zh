If we now place the argument Sin [ x ] over the argument x, then we see a new kind of amplitude modulation, namely that as x increases the amplitude decreases, which leads to Sinc-function behavior.

```
Plot[Sin[x]/x, {x, -100, 100}]
```

![](bbox=[0.163, 0.193, 0.796, 0.483])

By placing x^2 in the denominator, the function sincs out faster.

```
Plot[Sin[x] / x^2 , {x, -100, 100}]
```

![](bbox=[0.163, 0.593, 0.796, 0.883])

Squaring x inside the Sin [ x ] and in the denominator just decreases frequency and amplitude.