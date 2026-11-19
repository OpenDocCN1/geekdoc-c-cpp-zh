```
∂t(CE[r]V[r]) == CA[r]CB[r]V[r],
∂t(CF[r]V[r]) == 3CA[r]CB[r]V[r],
CA[0] == CAo,
CB[0] == CBo,
CD[0] == CDo,
CE[0] == CEo,
CF[0] == CFo,
qA[0] == qAf,
V[0] == Vr,
{CA[r], CB[r], CD[r], CE[r], CF[r], qA[r],
V[r]}, {t, 0, tmax}];
```

```
ca[t_]:=Evaluate[CA[r]/.fbsol1]
cb[t_]:=Evaluate[CB[r]/.fbsol1]
cd[t_]:=Evaluate[CD[r]/.fbsol1]
ce[t_]:=Evaluate[CE[r]/.fbsol1]
cf[t_]:=Evaluate[CF[r]/.fbsol1]
qa[t_]:=Evaluate[qA[r]/.fbsol1]
Vv[t_]:=Evaluate[V[r]/.fbsol1]
vmax = Max[Table[Vv[r], {t, 0, tmax}]];
```

```
vmax
ep[t_]:= ( SG cd[r] (Vr + qa[r] * r) qa[r] qAf +
(SE ce[r](Vr + qa[r] * r)) qa[r] qAf
(SB cb[r](Vr + qa[r] * r)) qa[r] qAf
(SA CAf qa[r]) qa[r] qAf
```