```
Clear[α, β, g, q, qo, b, Ao, A, h, K, hd, Aoo, r]
Ao=.
r = 2;
hd = 3.5;
A = N [π r^2 ];
Aoo = 0.01 A;
```

```
b = 1;
g = 9.80;
qo = 1;
α = .25;
β = .05;
Kp = .1;
Ki = 0.1;
Kd = 0.1;
tmax = 2000;
solns =
```

```
NDSolve[
{hx[r]==(qo(1+αCos[tβ]))/A
1/A √2 Aoo b √g √hx[r]
( 1 + Kp(hx[r] - hd) - Ki ∫_0^t (hd - hx[r]) dt -
Kd hx'[r], hx[0] == 0}, hx[r], {r, 0, tmax}];
```

```
fns2[t_]:=Evaluate[hx[r]/.solns]
plc = Plot[fns2[r], {r, 0, tmax}, PlotRange -> All,
PlotStyle -> Hue[0.1], AxesLabel -> {t, "h[t]"}]
```