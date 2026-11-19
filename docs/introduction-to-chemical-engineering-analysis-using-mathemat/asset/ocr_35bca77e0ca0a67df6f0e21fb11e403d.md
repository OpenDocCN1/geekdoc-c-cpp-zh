$$\theta_B \rightarrow \frac{C_B K_B}{C_A K_A + C_B K_B + \sqrt{C_{H2} K_{H2}} + 1} $$

$$\theta_H \rightarrow \frac{\sqrt{C_{H2} K_{H2}}}{C_A K_A + C_B K_B + \sqrt{C_{H2} K_{H2}} + 1} }$$

The surface reaction rate begins to take shape:

+   - $$r_{A+2H \leftrightarrow B, surf} = k_{A+2H \leftrightarrow B, surf} C_{A, surf} C_{H, surf}^2 - k_{B \rightarrow A+2H, surf} C_{B, surf} C_{empty, sites}^2$$
+   - $$r_{A+2H \leftrightarrow B, surf} = k_{A+2H \leftrightarrow B, surf} C_{A, surf} C_{H, surf}^2 \left( \frac{C_{tot}^3}{C_{tot}^3} \right) - k_{B \rightarrow A+2H, surf} C_{B, surf} C_{empty, sites}^2 \left( \frac{C_{tot}^3}{C_{tot}^3} \right)$$
+   - $$r_{A+2H \leftrightarrow B, surf} = k_{A+2H \leftrightarrow B, surf} C_{tot}^3 \theta_A \theta_H^2 - k_{B \rightarrow A+2H, surf} C_{tot}^3 \theta_B \theta^2$$
+   - $$r_{A+2H \leftrightarrow B, surf} = k_{A+2H \leftrightarrow B, surf} C_{tot}^3 \theta_A \theta_H^2 - k_{B \rightarrow A+2H, surf} C_{tot}^3 \theta_B (1 - \theta_H - \theta_A - \theta_B)^2$$
+   - $$r_{A+2H \leftrightarrow B, surf} = k_{A+2H \leftrightarrow B, surf} C_{tot}^3 (\theta_A \theta_H^2 - \frac{\theta_B (1 - \theta_H - \theta_A - \theta_B)^2}{K_{A+2H \leftrightarrow B, surf}})$$

This begins to look a bit formidable because of the algebra that would be involved in manipulating this expression. We will let Mathematica do most of the algebraic manipulations by following these steps that use PowerExpand to expand the higher order terms, Together, which brings separate terms over the same denominator and FullSimplify, which does just that. Here is the result of this approach to the parenthetical expression of the right-hand side of the rate expression:

```
Clear[K]

$$\theta_A = \frac{C_A K_A}{1 + C_A K_A + C_B K_B + \sqrt{C_{H2} K_{H2}}}$$;

$$\theta_B = \frac{C_B K_B}{1 + C_A K_A + C_B K_B + \sqrt{C_{H2} K_{H2}}}$$;

$$\theta_H = \frac{C_{H2} K_{H2}}{C_{H2} K_{H2} + (1 + C_A K_A + C_B K_B) \sqrt{C_{H2} K_{H2}}}$$;

FullSimplify[

Together[

PowerExpand [ \theta_A \theta_H^2 - \frac{\theta_B (\theta_A - \theta_B - \theta_H + 1)^2}{K_{A+2H \leftrightarrow B, surf}} ]

]

]
```

$$\frac{-C_B K_B + C_A C_{H2} K_A K_{H2} K_{A+2H \leftrightarrow B, surf}}{(1 + C_A K_A + C_B K_B + \sqrt{C_{H2}} \sqrt{K_{H2}})^3 K_{A+2H \leftrightarrow B, surf}}$$