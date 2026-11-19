(
\sqrt{CAf}\sqrt{2\pi}\sqrt{qA} + CBoe \frac{(CAo - CBo)^2 kabV}{2CAfqA} \frac{1}{\sqrt{kab}\pi}
\sqrt{V} \left( Erf \left[ \frac{(-CAo + CBo)\sqrt{kab}\sqrt{V}}{\sqrt{2}\sqrt{CAf}\sqrt{qA}} \right] + Erf \left[ \frac{\sqrt{kab}(CAfqAt + (CAo - CBo)V)}{\sqrt{2}\sqrt{CAf}\sqrt{qA}\sqrt{V}} \right] \right);

cd[t_]:=

CBo + CDo -

(
\sqrt{CAf}CBoe - \frac{kab(CAfqAt + 2(CAo - CBo)V)}{2V} \sqrt{2\pi}\sqrt{qA}
)
/
(
\sqrt{CAf}\sqrt{2\pi}\sqrt{qA} + CBoe \frac{(CAo - CBo)^2 kabV}{2CAfqA} \frac{1}{\sqrt{kab}\pi}
\sqrt{V} \left( Erf \left[ \frac{(-CAo + CBo)\sqrt{kab}\sqrt{V}}{\sqrt{2}\sqrt{CAf}\sqrt{qA}} \right] + Erf \left[ \frac{\sqrt{kab}(CAfqAt + CAoV - CBoV)}{\sqrt{2}\sqrt{CAf}\sqrt{qA}\sqrt{V}} \right] \right);

Plot[{ca[t], cb[t], cd[t]},

{t, 0, tmax},

PlotStyle -> {Hue[0.3], Hue[0.6], Hue[0.9]},

AxesLabel -> {"t", "Ci[t]"},

PlotLabel -> "blue=Cb, purple=Cd, green=Ca"]]

analytical[20000]