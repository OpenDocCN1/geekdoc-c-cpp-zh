```
l[["ParameterTable", "RSquared"]]
```

| | Estimate | Standard Error | t-Statistic | P-Value |
|---|---|---|---|---|
| 1 | 0.998469 | 0.00017639 | 5660.57 | 7.626265092243176`*^-262 , 0.999423 |
| x | 0.75486 | 0.00187099 | 403.455 | 4.9530918721416005`*^-154 |

```
q[["ParameterTable", "RSquared"]]
```

| | Estimate | Standard Error | t-Statistic | P-Value |
|---|---|---|---|---|
| a | 0.250775 | 0.00270755 | 92.6206 | 2.1463925902800284`*^-93 |
| b | 0.699006 | 0.000633721 | 1103.02 | 3.0849431561809707`*^-193 , 1. |
| c | 1.00017 | 0.0000259962 | 38473.8 | 0. |

The first command loads the parameter data and the second provides the $r^2$ values. Both models fit well with the quadratic fit doing slightly better.

We can now return the problem of the feeding a salt and water to a mixing vessel that initially contains water, and from which the flow of the flow is governed by gravity without the assumption of ideality:

Total: \(\frac{d\rho_{\text{soln}} V}{dt} = \rho_l q_l + \mathring{m}_s - \rho_{\text{soln}} q_{\text{soln}}\)

Solvent: \(\frac{d C_l V}{dt} = \rho_l q_l - C_{l, \text{soln}} q_{\text{soln}}\)

Solute: \(\frac{d C_{x, \text{soln}} V}{dt} = \mathring{m}_s \cdot C_{s, \text{soln}} q_{\text{soln}}\)

The total material balance now becomes:

Total: \(\frac{d \left[ \rho_l + y C_{s, \text{soln}} \right]}{dt} = \rho_l q_l + \mathring{m}_s - \left[ \rho_l + y C_{s, \text{soln}} \right] b A \Omega \sqrt{\frac{2g}{A} V}\)

Recall that \(\rho_l\) is just the density of the pure liquid solvent, and that h [ t | t ] = \(\frac{V[t]}{A}\) can be replaced into Torricelli's Law. These equations have become complicated enough that we shall define the density up-front and let NDSolve handle the work of solving the simultaneous equations.