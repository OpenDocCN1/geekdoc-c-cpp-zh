Solve::tdep The equations appear to involve the variables to be solved for in an essentially non-algebraic way.

DSolve::dsing Unable to fit initial/boundary conditions ({Ca[ 0 ] == 1, Cb[ 0 ] == 0, Cd[ 0 ] == Cdo }).

{ }

Alternatively, if we set the initial concentrations of B and D equal, then we can re-express Cd in terms of Cb. Now, we can solve analytically as follows:

```
Remove[ca, Cb, Ca, Cb, Cd, ka, kb, Cao, Cbo, r]
```

```
Clear[kA , kB , CAo , CBo , ΦAo , ΦBo , ΦDo , ΦDo]
```

```
rvrsol2 = FullSimplify[DSolve[
{Ca'[r] == -kaCa[r] + kbCb[r]^2,
Cb'[r] == +kaCa[r] - kbCb[r]^2,
Ca[0] == Cao, Cb[0] == Cbo},
{Ca[r], Cb[r]}, r]
```

```
cb1[t_]:=Evaluate[Cb[r]/.rvrsol2[[1, 1]]]
ca1[t_]:=Evaluate[Ca[r]/.rvrsol2[[1, 2]]]
cb2[t_]:=Evaluate[Cb[r]/.rvrsol2[[2, 1]]]
ca2[t_]:=Evaluate[Ca[r]/.rvrsol2[[2, 2]]]
```

```
{{ {Cb[r] -> \frac{1}{2kb} (-ka + \sqrt{ka}\sqrt{ka + 4(Cao + Cbo)kb}
Tanh [\frac{1}{2}\sqrt{ka}\sqrt{ka + 4(Cao + Cbo)kb}r
-ArcTanh [\frac{ka + 2Cokb}{\sqrt{ka}\sqrt{ka + 4(Cao + Cbo)kb}}])],
Ca[r] -> \frac{1}{2kb} (ka + 2(Cao + Cbo)kb - \sqrt{ka}\sqrt{ka + 4(Cao + Cbo)kb}
Tanh [\frac{1}{2}\sqrt{ka}\sqrt{ka + 4(Cao + Cbo)kb}r
```