```
cs'[r]==- - cs[r] qsoln ,
    Vo ,
cs[0] == cso,
{cl[r],cs[r]},r,];
cl4[t_]:=Evaluate[cl[r]/.a4[[1]]];
cs4[t_]:=Evaluate[cs[r]/.a4[[1]]];
```

We check these results by putting them both back into the differential equations to be sure that they are correct. If they are correct, then once again the response will be the logical True.

```
Simplify [ ∂_r cl4[r] == (ρl - cl4[r]) qsoln / Vo ]
```

```
Simplify [ ∂_r cs4[r] == - cs4[r] qsoln / Vo ]
```

True

True

Reasonable values of the parameters are applied, and we can then graph the results to see the behavior over time.

```
ql = 10;
A = 10;
qsoln = ql;
ho = 10;
tmax = 100;
Vo = Aho;
cso = 0.5;
ρl = 1;
clo = 1 + 0.9cso - cso;
pla4C = Plot[{cl4[r], cs4[r]}, {t, 0, tmax},
```