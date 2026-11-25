
where \(\phi^{(i)}\) is the number of units of asset \(i\) in the portfolio. The time \(t_0\) value of the portfolio is then given by

\(\displaystyle V_0(\phi) = \sum_{i=1}^M \phi^{(i)} S_i\)

and its time \(t_1\) value \(V_j(\phi)\) in state \(j\) is

\(\displaystyle V_j(\phi) = \sum_{i=1}^M \phi^{(i)} S_{ij}\)

In this setting we can state

## Definition 3.3 An arbitrage opportunity is a portfolio \(\phi \in \mathbb{R}^M\), such that

\(\displaystyle V_0(\phi) < 0 \quad \text{and, for all states } j \quad V_j(\phi) \ge 0 \quad (3.1)\)

(3.1) is sometimes called strong arbitrage, whereas weak arbitrage would be a portfolio \(\phi\), such that

\(\displaystyle V_0(\phi) \le 0 \quad \text{and, for all states } j \quad V_j(\phi) \ge 0 \quad (3.2)\)

with \(V_j(\phi) > 0\) for at least one state \(j\).

In the following, without loss of generality, we will take \(S_1\) to be the numeraire.

## Theorem 3.4 The absence of arbitrage is equivalent to the existence of a risk neutral probability measure.

PROOF: To show that the existence of a risk neutral probability measure implies the absence of arbitrage, let \(p_j\) denote the risk neutral probability of the state \(j\). Then the time \(t_0\) value of any portfolio \(\phi\) is given by its expected discounted payoff, i.e.

\(\displaystyle \frac{V_0(\phi)}{S_1} = \sum_{j=1}^N p_j \sum_{i=1}^M \phi^{(i)} \frac{S_{ij}}{S_1} = \sum_{j=1}^N p_j \frac{V_j(\phi)}{S_{1j}}\)

If \(V_j(\phi) \ge 0\) for all \(j\), this implies \(V_0(\phi) \ge 0\), because \(p_j \ge 0\). Thus there is no strong arbitrage opportunity. If furthermore all states have positive probability (\(p_j > 0\)), then there is no weak arbitrage opportunity.

To show that the absence of arbitrage implies the existence of a risk neutral probability measure, we need the following

## Lemma 3.5 (Minkowski/Farkas-Lemma) Let \(S\) be a real \(M \times N\) matrix and \(\mathcal{A} = \{ \phi \in \mathbb{R}^M | S^\top \phi \ge 0 \}\). Then there exists a vector \(\lambda \in \mathbb{R}^M\) with

\(\displaystyle \lambda^\top \phi \ge 0 \quad \forall \phi \in \mathcal{A}, \quad (3.3)\)

if and only if there exists a non-negative vector \(\pi \in \mathbb{R}^N\) with

\(\lambda^\top = \pi^\top S^\top. \quad (3.4)\)

In the current setting of Theorem 3.4, \(S\) is the matrix of the future payoffs of the assets, i.e.

\[
S = \begin{pmatrix} S_{11} & S_{12} & \cdots & S_{1N} \\ S_{21} & S_{22} & \cdots & S_{2N} \\ \vdots & \vdots & \ddots & \vdots \\ S_{M1} & S_{M2} & \cdots & S_{MN} \end{pmatrix}
\]

and thus \(\mathcal{A}\) can be interpreted as the set of all portfolios with non-negative payoffs. No arbitrage then requires that there is price vector \(\lambda\) (where \(\lambda_i = S_i\) is the time \(t_0\) price of the \(i\)-th asset) with

\(\lambda^\top \phi \ge 0 \quad \forall \phi \in \mathcal{A},\)

Lemma 3.5 then implies the existence of a non-negative vector \(\pi\) satisfying (3.4), which can be interpreted as a vector of state prices. Normalising state prices as in Section 3.1.1, we get a risk neutral probability measure, i.e.

\(p_j = \frac{\pi_j}{\sum_{j=1}^N \pi_j}\)

## Definition 3.6

- A vector of payoffs \(Z = \{Z_1, \dots, Z_N\}\) is called attainable, if there exists a portfolio \(\phi\), such that for all states \(j\), \(V_j(\phi) = Z_j\).
- This portfolio is called the replicating portfolio (or hedge portfolio) for the payoff \(Z\).
- If the payoff of the \(i\)-th asset can be replicated by a portfolio of the remaining assets, then the \(i\)-th asset is called redundant.
- If all possible payoffs \(Z \in \mathbb{R}^N\) are attainable, the market is complete.

Clearly, for a market to be complete, we must have \(M \ge N\). If there are no redundant securities, then \(M \le N\).

## Example 3.7

An arbitrage opportunity? Consider the three price processes in Figure 3.4. Note that the first asset is obviously riskless with an interest rate of zero, thus in this case the state prices are identical to the risk neutral probabilities. Any two of the three assets complete the market, and we could use any two assets to derive the state prices. Using the first and second asset, we have

\(100\phi_1 + 75\phi_2 = 1\)
\(100\phi_1 + 25\phi_2 = 0\)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_104_0.png)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_104_1.png)

Figure 3.4 An arbitrage opportunity?

Figure 3.5 An incomplete market

which yields

\(\Rightarrow \quad \phi_1 = -0.005 \quad \phi_2 = 0.02\)
\(\Rightarrow \quad p_{up} = \pi_{up} = 100\phi_1 + 50\phi_2 = 0.5\)
\(\Rightarrow \quad p_{down} = 0.5\)

However, the current value of the third asset does not equal its discounted expected future value:

\(80 \neq 40p_{up} + 160p_{down} = 100\)

Thus we can make a riskless profit by *buying* the third asset and going *short* the replicating portfolio, which we can calculate by

\(100\phi_1 + 75\phi_2 = 40\)
\(100\phi_1 + 25\phi_2 = 160\)

resulting in

\(\Rightarrow \quad \phi_1 = 2.2 \quad \phi_2 = -2.4\)

It is easily verified that if we buy one unit of the third asset, sell 2.2 units of the first asset and buy 2.4 units of the second, all future payoffs cancel and we make an immediate arbitrage profit of 20.

Note that in this example, no risk neutral probability measure exists, as any probability measure derived using two of the three asset price processes will be inconsistent with the price process of the remaining asset.

## Example 3.8 *An incomplete market.*

Consider the two price processes in Figure 3.5. Trying to price by replication a call option with strike 80 on the second asset leads to the system of equations

\(100\phi_1 + 150\phi_2 = 70\)
\(100\phi_1 + 100\phi_2 = 20\)
\(100\phi_1 + 50\phi_2 = 0\)

which cannot be solved, thus the option cannot be replicated and the market is incomplete.

A valid set of risk neutral probabilities (taking the first asset as numeraire) would be

\(p_1 = \frac{1}{3} \quad p_2 = \frac{1}{3} \quad p_3 = \frac{1}{3}\)

as this ensures that the time \(t_0\) value of all assets equals their discounted expected payoff. However, any set of \(p_1, p_2, p_3\) satisfying

\(100 = 100(p_1 + p_2 + p_3) \quad (3.5)\)
\(100 = 150p_1 + 100p_2 + 50p_3 \quad (3.6)\)

would also constitute a valid risk neutral probability measure, e.g., \(p_1 = \frac{1}{7}, p_2 = \frac{1}{7}, p_3 = \frac{1}{2}\). In this case, there is an infinite number of risk neutral probability measures and a range of arbitrage-free prices for the option — the risk neutral probabilities are unique only if the market is complete.

To determine the arbitrage-free price bounds on the option, we solve the equations (3.5)-(3.6) in terms of one of the variables, say \(p_1\):

\(p_3 = p_1 \quad p_2 = 1 - 2p_1\)

Then the price of the option must satisfy

\(C = 70p_1 + 20p_2 + 0p_3\)
\(= 70p_1 + 20(1 - 2p_1) = 20 + 30p_1 \quad (3.7)\)

Thus we have the minimum arbitrage-free price of 20 for \(p_1 = 0\) and the maximum arbitrage-free price of 50 for \(p_1 = 1\).

If the option price lies outside these bounds, there is an arbitrage opportunity. Suppose that the option price is 10, i.e. the option is too cheap. Consequently, we can make a riskless profit by buying the option and taking an offsetting position in the two original assets. To work out the arbitrage strategy, substitute \(C = 10\) into (3.7), yielding \(p_1 = p_3 = -1/3\). Since the risk neutral probabilities (and therefore the state prices) for states 1 and 3 are negative, any portfolio with positive payoffs on these states (and zero in state 2) represents an arbitrage opportunity. Denote by \(\phi_3\) the position in the option and solve

\(100\phi_1 + 150\phi_2 + 70\phi_3 = 1\)
\(100\phi_1 + 100\phi_2 + 20\phi_3 = 0\)
\(100\phi_1 + 50\phi_2 + 0\phi_3 = 1\)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_106_0.png)

Figure 3.6 A one-period binomial model

resulting in

\(\phi_1 = \frac{1}{30} \quad \phi_2 = -\frac{7}{150} \quad \phi_3 = \frac{1}{15}\)

This portfolio has a non-negative future payoff and an initial price of

\(100\phi_1 + 100\phi_2 + 10\phi_3 = -\frac{2}{3}\)

i.e. setting up the portfolio yields an immediate risk-free profit of 0.67.

## 3.2 Hedging and arbitrage-free pricing in a binomial lattice model

### 3.2.1 The one-period case

Figure 3.6 shows a typical one-period binomial model. The risky asset has an initial value of \(S\), which can move either upwards by a multiplicative factor of \(u\) or downwards by a factor of \(d\). The riskless asset is represented by the accumulation factor \(R\), where \(R = 1 + r\) when \(r\) is the riskless interest rate with simple compounding.

Options are priced by the same hedging argument as in Section 3.1. Consider a derivative which pays \(f_{up}\) in the “up” state and \(f_{down}\) in the “down” state. The replicating portfolio \((\phi_1, \phi_2)\) is then determined by the equations

\(\phi_1 u S + \phi_2 R = f_{up}\)
\(\phi_1 d S + \phi_2 R = f_{down}\)
