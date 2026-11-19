The solution is valid as LHS and RHS are equal. But notice that Ca[t ] will go to zero, if Cao = Cbo. It is because, we implicitly assumed they were not equal when we solved the differential equation. If they were zero, then the right most term would disappear, but since we retained it, we made an implicit assumption that they were not equal.

This solution is one that we would like to explore as we did with the previous solution for the first order rate equation. To do so we could at this point convert the solution for Ca[t] into one that is non-dimensionalized. In fact it would be easier to have non-dimensionalized equation to be solved in the first place, and we will learn more by doing so. Hence, we will re-work the differential equation and resolve it.

```
dCa/dt = -k Ca^2 + k Ca (Cao - Cbo)
```

Firstly, we will let Φa = Ca/Cao and Φb = Cb/Cao, once again. In this case we can multiply through on both sides of the equation by Cao/Cao. In the case of the first term on the RHS, we will multiply by Cao^2/Cao^2. This yields:

```
Cao dΦa/dt = -k Cao^2 Φa^2 + k Cao Φa (Cao - Cbo)
```

If we divide each side by the residual Cao on the LHS, then we find:

```
dΦa/dt = -k Cao Φa^2 + k Φa (Cao - Cbo)
```

Instead of kt = τ from the first order rate, for the second order rate we have found that k Cao t = τ . We can group the rate constant and the initial concentration of A parenthetically to give:

```
k Cao t = τ
(k Cao) t = τ
k' t = τ
```

The product of k and Cao has units of inverse time, the same as the first order rate constant. Thus, we can identify the product (k Cao) as the new rate constant k' and this is now a pseudo-first order rate constant. Of course the choice of Cao was arbitrary; if we had chosen to non-dimensionalize in terms of Cbo, then k' would still be pseudo-first order, but it would be the product of Cbo and k. We can immediately see that if we had run a kinetics experiment with B in such great excess over A that its concentration change would have been undetectable, we would observe first order kinetics rather than second order overall kinetics.