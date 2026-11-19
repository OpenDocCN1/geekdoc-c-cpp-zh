```
```
{Graphics[
Plot[{(CAfqAfMwa tmax) + CBoVr Mwb,
cb[t]/v[t] Mwb, cd[t]/v[t] Mwd], {t, 0, tmax},
AxesLabel -> {t, "mi/[ti]"} ,
PlotStyle -> {},
PlotLabel -> "Blue=m[A+B], Green=mD, Gold=mB"]
]
},
```
```

```
```
{Graphics[Plot[ep[t], {t, 0, tmax},
PlotRange -> All, PlotStyle -> {},
AxesLabel -> {t, "$[ti]"},
PlotLabel -> "Value"]
]
},
```
```

```
```
{Graphics[Plot[{(v[t])}, {t, 0, tmax},
PlotRange -> All,
AxesLabel -> {t, "V[ti]"},
PlotStyle -> Hue[0, .5, .5]]]} ]
```
```

In this case we have written the economic potential in a way that uses computed masses of reactants and products and their value per unit mass as well. Hence, we go from concentration to moles and moles to mass with the molecular weight

```
ep[t] = ($D cd[t] v[t] Mwd - $B cb[t]v[t] Mwb - $A CAf qAf Mwa t)
```

Here is the function with all the parameters labeled:

```
semi2[{CAf_,CAo_CBo_CDo_],kab_,qAf_,($D_,$B_,$A_,},{ Mwd_, Mwb_, Mwa_}, Vr_,
tmax_]
```

```
semi2[{1, 0, .1, 0}, .1, .001, {20, 5, 4}, {60, 40, 20},100, 15000]
```