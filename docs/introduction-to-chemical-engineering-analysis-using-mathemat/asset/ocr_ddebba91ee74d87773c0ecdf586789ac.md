We see that as the temperature parameter is increased, (blue to lavender - semi-dark gray to mid gray in the print version), the breadth of the distribution increases, and the maximum, shifts to higher speeds. We can recast the distribution in terms of energy by making a change of the variable. We do so by observing that the kinetic energy is equal to \(\frac{mv^2}{2}\). We need to find the derivative, \(\partial_{KE}v\), and then we need to make the replacements in the distribution function:

```
v = \left( \frac{2KE}{m} \right)^{\frac{1}{2}}
```

```
\sqrt{2} \sqrt{\frac{KE}{m}}
```

∂KEv//PowerExpand

```
\frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}}
```

Thus \(\partial_{KE}v = \frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}}\partial E\) and with the change of variable we have:

```
\left( \frac{M}{2\pi RT} \right)^{3/2} 4\pi \frac{2KE}{M} \text{Exp} \left[ - \frac{Mv^2}{2RT} \right] \frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}} dE
```

which we can expand and simplify to:

```
\frac{e n M}{2 e^{-m RT} \sqrt{\pi n}}
```

```
\left( \frac{M}{2\pi RT} \right)^{3/2} 4\pi \frac{2KE}{M} \text{Exp} \left[ - \frac{Mv^2}{2RT} \right] \frac{1}{\sqrt{2}\sqrt{KE}\sqrt{m}} dE
```

```
\frac{2 dE e^{- \frac{Mv^2}{2RT}} \sqrt{KE} \left( \frac{M}{RT} \right)^{3/2}}{\sqrt{m} M \sqrt{\pi}}
```

```
\frac{2 e^{- \frac{KE M}{m RT}} \sqrt{KE} \text{PowerExpand} \left[ M^{-3/2} \left( \frac{M}{RT} \right)^{3/2} \right]}{\sqrt{\pi}}
```