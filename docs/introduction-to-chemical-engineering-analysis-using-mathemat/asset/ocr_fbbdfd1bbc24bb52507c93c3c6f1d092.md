(
    Erf [ \frac{(-CAo + CBo)\sqrt{kab}\sqrt{V}}{\sqrt{2}\sqrt{CAf}\sqrt{qA}} ] +
    Erf [ \frac{\sqrt{kab}(CAf qA t + (CAo - CBo)V)}{\sqrt{2}\sqrt{CAf}\sqrt{qA}\sqrt{V}} ] )
)

```
cd[t_]:=
CBo + CDo -
( \sqrt{CAf} CBo e^{- \frac{kab t (CAf qA t + 2(CAo - CBo)V)}{2V}} \sqrt{2\pi} \sqrt{qA} ) /
( \sqrt{CAf} \sqrt{2\pi} \sqrt{qA} + CBo e^{\frac{(CAo - CBo)^2 kab V}{2CAf qA}} \sqrt{kab} \pi \sqrt{V} )
( Erf [ \frac{(-CAo + CBo)\sqrt{kab}\sqrt{V}}{\sqrt{2}\sqrt{CAf}\sqrt{qA}} ] +
Erf [ \frac{\sqrt{kab}(CAf qA t + CAo V - CBo V)}{\sqrt{2}\sqrt{CAf}\sqrt{qA}\sqrt{V}} ] ) )
```

As we have learned, the next step should be to test these solutions for their validity by placing them back in the rate equations, and simplifying the results:

```
Simplify [ \partial_t ca[t] == \frac{CAf qA}{V} - kAB ca[t] cb[t] ]
True
Simplify [ \partial_t cb[t] == - kAB ca[t] cb[t] ]
True
Simplify [ \partial_t cd[t] == + kAB ca[t] cb[t] ]
True
```

The solutions for the concentrations, though intricate and lengthy, are shown to be valid. We can proceed to check them further by determining if they go back to the proper initial values of concentration when time goes to zero: