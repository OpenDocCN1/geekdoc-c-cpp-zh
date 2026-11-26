![](bbox=[0.16, 0.1, 0.45, 0.29])

![](bbox=[0.55, 0.1, 0.84, 0.29])

(a) Tolerance Thresholds for H1

(b) Tolerance Thresholds for H2

# Figure 3.8: The effect of tolerance thresholds.

host), this occurs when the threshold is around \(1 \times 10^{-6}\) (see Figure 3.8a); for H2 (the sum of hosts does not differ from the initial total), it occurs when the threshold is around \(2 \times 10^{-8}\) (see Figure 3.8b).

It can be difficult to set the threshold appropriately in advance, since the optimum value depends upon the hypothesis being tested. However, we discovered numerical error in H1 is dominated by a stopping condition in the solver (by default, at no more than \(1 \times 10^{-6}\) from the correct value). The optimum threshold for H2 appears to be smaller than H1, because adding up the compartments cancels out some of the error. Yet, in the worst case, these errors accumulate instead of cancelling out. Error in the mathematical derivations is dominated by the use of numerical operations whose results cannot be represented precisely by the data type. Experimentation is required to choose an appropriate tolerance threshold for the various interacting sources of error, but a better understanding of these errors helps us test our hypotheses.

There are also some issues due to the way in which the equation for \(I_t\) in H14 is written. When \(\gamma\) and \(t\) are big, and \(\mu\) is small, the term \(e^{(\gamma-\mu)t}\) will evaluate to infinity (as it is outside the range of representable numbers). Subsequently, when multiplied by \(e^{-\gamma t}\) (which evaluates to zero due to the limits of precision), the result is NaN (not a number) for many time steps. This problem can be avoided by separating out the \(e^{-\mu t}\) and \(e^{\gamma t}\) terms such that they go to zero rather than infinity when the exponents become large: \(I_t = \frac{E_0(e^{\gamma t} - e^{-\gamma t}) + I_0(\gamma - \mu)e^{-\mu t}}{\gamma - \mu}\). A special case must also be constructed for \(\gamma = \mu\), to avoid problems due to division by zero.

# 3.4.5 Summary

Iterative hypothesis testing is easy for scientists to use because it is modelled on the scientific method. It found discrepancies in all but one of the