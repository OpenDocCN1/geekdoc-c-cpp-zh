| | Fixed strike | | Floating strike | |
|---|---|---|---|---|
| | V<sup>(1)</sup> | V<sup>(2)</sup> | V<sup>(1)</sup> | V<sup>(2)</sup> |
| # of assets N = | 1 | | 1 | |
| Payoff dimension n = | $\bar{N}$ | | $\bar{N}$ | |
| # of observation times M = | $\bar{N}$ | | $\bar{N}$ | |
| Exercise dimension m = | 1 | | 1 | |
| Asset index mapping \(\tilde{\tau}(i) = \) | 1 | | 1 | |
| Time index mapping \(\tilde{k}(k) = \) | k | | k | |
| Payoff powers \(\alpha\) | $\frac{1}{N+\bar{N}}$ | 0 | $\alpha_{\bar{N}} = 1$<br>$\alpha_{i \neq \bar{N}} = 0$ | $\frac{1}{N+\bar{N}}$ |
| Sign matrix S | 1 | 1 | 1 | 1 |
| Indicator powers A | $\frac{1}{N+\bar{N}}$ | $\frac{1}{N+\bar{N}}$ | $A_{1,\bar{N}} = 1 - \frac{1}{\bar{N}}$<br>$A_{1,j \neq \bar{N}} = -\frac{1}{\bar{N}}$ | $A_{1,\bar{N}} = 1 - \frac{1}{\bar{N}}$<br>$A_{1,j \neq \bar{N}} = -\frac{1}{\bar{N}}$ |
| Thresholds a | $K(\tilde{X}_{Geo}(t))^{\frac{N}{N+\bar{N}}}$ | $K(\tilde{X}_{Geo}(t))^{-\frac{\bar{N}}{N+\bar{N}}}$ | $K(\tilde{X}_{Geo}(t))^{\frac{N}{N+\bar{N}}}$ | $K(\tilde{X}_{Geo}(t))^{-\frac{\bar{N}}{N+\bar{N}}}$ |

Table 4.1 Inputs to calculate the price of fixed and floating strike discretely monitored geometric average options using the Skipper/Buchen formula.