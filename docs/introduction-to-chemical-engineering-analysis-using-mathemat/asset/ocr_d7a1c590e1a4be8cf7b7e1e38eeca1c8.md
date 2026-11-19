What if we do not make the steady state approximation? What if, instead, we solve the three equations outright and examine the solutions. In the code below we do just that - we solve the equations, we assign the results to functions and then we test the results in the equations.

```
Clear[Cao, Cbo, Ca, Cb, Cm, ca, cb, ca*, kf1,
kr1, kf2, solns]
Ca*=.
solns = FullSimplify[
DSolve[{∂_t Ca[r] == -kf1 Ca[r] Cm + kr1 Ca*[r] Cm,
∂_t Ca*[r] == kf1 Ca[r] Cm - kr1 Ca*[r] Cm - kf2 Ca*[r],
∂_t Cb[r] == kf2 Ca*[r],
Ca[0] == Cao, Ca*[0] == 0, Cb[0] == 0} ,
{Ca[r], Ca*[r], Cb[r]}, t]]
ca[t_] := Evaluate[Ca[r] /. solns[[1]]]
ca*[t_] := Evaluate[Ca*[r] /. solns[[1]]]
cb[t_] := Evaluate[Cb[r] /. solns[[1]]]
FullSimplify[{∂_t ca[r] == -kf1 ca[r] Cm + kr1 ca*[r] Cm,
∂_t ca*[r] == kf1 ca[r] Cm - kr1 ca*[r] Cm - kf2 ca*[r],
∂_t cb[r] == kf2 ca*[r]}]
```

{{Ca[r]] -> \left( Cao e^{\left(-\frac{1}{2} t \left(\sqrt{(Cm(kf1 + kr1) + kf2)^2 - 4 Cmkf1kf2} + Cm(kf1 + kr1) + kf2\right)\right)} \right.
\left. \left( e^{t \sqrt{(Cm(kf1 + kr1) + kf2)^2 - 4 Cmkf1kf2}} + Cmkf1 - Cmkr1 - kf2 
Cm(kr1 - kf1) + kf2 + \sqrt{(Cm(kf1 + kr1) + kf2)^2 - 4 Cmkf1kf2} 
+ e^{t \sqrt{(Cm(kf1 + kr1) + kf2)^2 - 4 Cmkf1kf2}} \sqrt{(Cm(kf1 + kr1) + kf2)^2 - 4 Cmkf1kf2}} \right) / \n 2 \sqrt{(Cm(kf1 + kr1) + kf2)^2 - 4 Cmkf1kf2},