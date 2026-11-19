```
CH2[0] == CH2o,
Cb[0] == Cbo,
{Ca[r], CH2[r], Cb[r]},
{t, 0, tmax}];

cA[t_]:=Evaluate[Ca[r]/.LHHW2]
cH2[t_]:=Evaluate[CH2[r]/.LHHW2]
cB[t_]:=Evaluate[Cb[r]/.LHHW2]

θ_A[t_]:= Ka cA[r]
      -----------------
      1 + Ka cA[r] + Kb cB[r] + √KH2 cH2[r]

θ_H[t_]:= Kb cB[r]
      -----------------
      1 + Ka cA[r] + Kb cB[r] + √KH2 cH2[r]

Plot[{cA[r], Cb[r]}, {t, 0, tmax},
AxesLabel -> {t, "Ca[t],Cb[t]"},
PlotStyle -> {Hue[0.5], Hue[0.6]},
PlotLabel -> Keq'= Keq",
Epilog -> {
{RGBColor[0, 0, 1], Dashed,
Line[
{{{0, Flatten[ NSolve[ Keq== α/(1-α)^2, α] ] [[2]][[1]]
2]] + .002},
{{tmax, Flatten[ NSolve[ Keq== α/(1-α)^2, α] ] [[2]][[1]]
2]] + .002}}
],
{RGBColor[0, 1, 1], Dashed,
Line[
{(0,

```