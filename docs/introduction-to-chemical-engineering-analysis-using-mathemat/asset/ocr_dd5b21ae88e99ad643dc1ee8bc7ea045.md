1 M aluminum sulfate with vigorous agitation. We will let the input flow rate be a constant until the target concentration (< 5 x 10^-3 molar) is reached and then it will go to zero. We do this with the following line of code:

qAf(t) = If [CB[r] < 5 x 10^-3, 0, qAf]

This is a way to simulate in the code the automatic shutoff of the feed after the concentration of the base in the unit drops to a number low enough to approximate zero.

```
Clear["Global`*"]
CAf = 1.;
CAo = 0;
CBo = 6.4;
CDo = 0;
CEo = 0;
CFo = 0;
kab = 100;
qAf = 1;
Vr = 1000;
$A = .075;
$B = .012;
$G = .673;
$E = .036;
$F = 0;
tmax = 1250;
fbso11 = NDSolve[
{qA[r] == If [CB[r] < 5 * 10^-3, 0, qAf],
V[r] == Vr + qA[r]),
∂ₜ(CA[r][V[r]]) == qA[r] - CA[r]CB[r]V[r],
∂ₜ(CB[r][V[r]]) == - CA[r]CB[r]V[r] ,
∂ₜ(CD[r][V[r]]) == CA[r]CB[r]V[r],
```