We can compute this value for q directly:

```
ka pgo Cs,tot
6.500101564086939 x 10^-14
(rhof - rhogo) / (As rho s V (1 - epsilon))
2.256979709752411 x 10^-18
%%%
28800.
```

According to this, if q = 28 800 cm^3 per second, the supply rate will be balanced by the adsorption rate early on.

```
q = 28800;
tmax = 40000;
b8 = Plot[((rhof - rhogo)q / ((1 - epsilon)As rho s V))t, {t, 0, tmax},
PlotStyle -> Hue[0.3]];
Show[b3, b5, b8, b7]
```

![](bbox=[0.25, 0.61, 0.75, 0.9])