![](bbox=[0.22, 0.1, 0.78, 0.44])

Figure 3.6 A one-period binomial model

resulting in

\(\phi_1 = \frac{1}{30} \quad \phi_2 = -\frac{7}{150} \quad \phi_3 = \frac{1}{15}\)

This portfolio has a non-negative future payoff and an initial price of

\(100\phi_1 + 100\phi_2 + 10\phi_3 = -\frac{2}{3}\)

i.e. setting up the portfolio yields an immediate risk-free profit of 0.67.

# 3.2 Hedging and arbitrage-free pricing in a binomial lattice model

# 3.2.1 The one-period case

Figure 3.6 shows a typical one-period binomial model. The risky asset has an initial value of \(S\), which can move either upwards by a multiplicative factor of \(u\) or downwards by a factor of \(d\). The riskless asset is represented by the accumulation factor \(R\), where \(R = 1 + r\) when \(r\) is the riskless interest rate with simple compounding.

Options are priced by the same hedging argument as in Section 3.1. Consider a derivative which pays \(f_{up}\) in the “up” state and \(f_{down}\) in the “down” state. The replicating portfolio \((\phi_1, \phi_2)\) is then determined by the equations

\(\phi_1 u S + \phi_2 R = f_{up}\)
\(\phi_1 d S + \phi_2 R = f_{down}\)