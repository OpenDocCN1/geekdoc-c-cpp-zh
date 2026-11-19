```
ρgo = MwPfi ;
RT
ρfi = 0.9MwPfi ;
RT
ρfj = 0.1MwPfi ;
RT
eqs = { ∂ρi[r] == ρfiqf - ρi[r]q ,
∂ρi[r] == ρfiqf - ρj[r]q _ (1 - ε)ρsAs(kaρj[r]J[Cstot - cj[r]] - kdcj[r]) ,
∂cj[r] == kaρj[r](Cstot - cj[r]) - kdcj[r] ;
res = NDSolve[{eqs, ρi[0] == ρgo, ρj[0] == 0,
cj[0] == 0}, {ρi[r], ρj[r], cj[r]}, {r, 0, tmax}];
{res[[1, 1, 2]], res[[1, 2, 2]], res[[1, 3, 2]]};
Plot[res[[1, 2, 2]]^(RT/Mw), {r, 0, tmax},
AxesLabel -> {"t (s)", "PJ (atm)"},
Epilog -> Line[{{0, ρfjRT/Mw}, {tmax, ρfjRT/Mw}}],
PlotRange -> {{0, tmax}, {0, 1.ρfjRT/Mw}},
PlotStyle -> {Dashed, Hue[0] }, PlotLabel -> " = ka"ka]
]
Manipulate[ads3[ka], {ka, 0.001, 10, .00001}]
```