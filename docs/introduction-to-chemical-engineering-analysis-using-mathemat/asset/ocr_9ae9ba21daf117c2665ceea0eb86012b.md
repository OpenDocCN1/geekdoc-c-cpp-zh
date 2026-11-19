```
As = 1.2 10^7( * cm^2 g^-1 *);
C_stot = 1. 10^-9(* g/cm^3 *);
tmax = 500000;
b = NDSolve[ { { \partial_t \rho_vjg[t][r] == \frac{\rho_fig * qf - \rho_vjg[t][r] * q}{\epsilon V},
\partial_t \rho_vjg[t][r] == \frac{\rho_fig * qf - \rho_vjg[t][r] * q}{\epsilon V} - \frac{(1 - \epsilon)}{\epsilon} \rho s As *,
\frac{\partial cvjs(t)}{\partial t} = ka \rho_vjg(t) (C_stot - cvjs(t)) - kdcvjs(t) \rho_vjg[0] == 1 \rho_0,
\rho_vjg[0] == 0 \rho_0,
cvjs[0] == 0,
({ \rho_vjg[t], \rho_vjg[t][r], cvjs[t] }, {t, 0, tmax}];
\rho_vjg[t_]:=Evaluate[\rho_vjg[r /. b]
\rho_vjg[t_][r] := Evaluate[\rho_vjg[r /. b]
ccvjs[t_][r] := Evaluate[cvjs[r /. b]
b1c = Plot[ \rho_vjg[t][r] * R * T * \frac{1}{M_W} , {t, 0, tmax},
AxesLabel ->
{"t (s)", "Pi (atm)"},
Epilog ->
Line[ { { 0, \rho_fig * R * T * \frac{1}{M_W} },
{ tmax, \rho_fig * R * T * \frac{1}{M_W} } ] ],
PlotRange -> { {0, tmax}, {0, 1.2 * \rho_fig * R * T * \frac{1}{M_W} } },
PlotStyle -> {Dashed, Hue[0]]]
b1c2 = Plot[ \rho_vjg[t][r] * R * T * \frac{1}{M_W} , {t, 0, tmax},
AxesLabel ->
{"t (s)", "Pi (atm)"},

```