![](bbox=[0.26, 0.1, 0.73, 0.39])

FIGURE 6.8 A constant area mapping used to reduce backplane wire lengths.

which is 952 × 10⁶ ft/s, i.e. a little under 1 ft/ns. In practice, transmission lines have capacitance and resistance and the speed of propagation of a signal will be attenuated. For an RC network the diffusion equation describes the propagation of signals:

```
RC \frac{dV}{dr} = \frac{d^2V}{dx^2} (6.4)
```

where R and C are the resistances and capacitances per unit length. The diffusion delay varies quadratically with length for constant R and C, and is the critical delay for on-chip signal propagation.

Returning to table 6.3, we see that although the RC delay remains constant during scaling, this figure is based on a scaled-down wire. It is reasonable to assume that the chip itself will remain the same size, so as to reap the benefits of the increased packing density. If this is so, distances will be relatively larger, with the net effect that tracks spanning the chip will be slower to respond by a factor of K², using the same drive capability. Indeed the situation is worse than this, for this absolute delay must really be compared to the now faster gate delay, which has scaled by K⁻¹, giving an overall perceived degradation of K³ in the responsiveness of a global wire. Although the effects of this unfavourable scaling are only just being felt, this factor is likely to have a major effect on the design of systems exploiting the new technologies. They will be blindingly fast at a local level, but increasingly