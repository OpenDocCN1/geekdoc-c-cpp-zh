\left( \sqrt{CAf}\sqrt{2\pi}\sqrt{qA} + CBoe \frac{(CAo - CBo)^2 kabV}{2CAfqA} \frac{1}{\sqrt{kab}}
\pi \sqrt{V} \left( \text{Erf} \left[ \frac{-(CAo + CBo)\sqrt{kab}\sqrt{V}}{\sqrt{2}\sqrt{CAf}\sqrt{qA}} \right] + \right.
\text{Erf} \left[ \frac{\sqrt{kab}(CAfqAt + (CAo - CBo)V)}{\sqrt{2}\sqrt{CAf}\sqrt{qA}\sqrt{V}} \right] \right) \right)

```
FullSimplify[cd[t]]
```

(CBo + CDo -
\left( \sqrt{CAf}CBoe^{-\frac{kab(CAfqAr + 2(CAo - CBo)V)}{2V}} \sqrt{2\pi} \sqrt{qA} \right) /
\left( \sqrt{CAf}\sqrt{2\pi}\sqrt{qA} + CBoe \frac{(CAo - CBo)^2 kabV}{2CAfqA} \frac{1}{\sqrt{kab}}
\pi \sqrt{V} \left( \text{Erf} \left[ \frac{-(CAo + CBo)\sqrt{kab}\sqrt{V}}{\sqrt{2}\sqrt{CAf}\sqrt{qA}} \right] + \right.
\text{Erf} \left[ \frac{\sqrt{kab}(CAfqAt + (CAo - CBo)V)}{\sqrt{2}\sqrt{CAf}\sqrt{qA}\sqrt{V}} \right] \right) \right)

The simplification has made these equations somewhat less unwieldy, but not much. Thankfully, we have Mathematica to manipulate and compute these functions. Notice that in the function for the concentration of D that the arguments of the exponentials are first order in time. Now, we can assign them to functions:

```
ca[t_] :=
```

\left( e^{\frac{kab(CAf qA t + (CAo - CBo)V)^2}{2CAf qA V}}
\left( \sqrt{CAf}\sqrt{2\pi}\sqrt{qA}