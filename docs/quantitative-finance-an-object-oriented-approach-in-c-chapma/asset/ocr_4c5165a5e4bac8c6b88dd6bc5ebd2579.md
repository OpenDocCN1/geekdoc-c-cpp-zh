| | Call | Put |
|---|---|---|
| | \(\sum_{p=1}^M L_t^+(t, X_{max}(X_{max}(t), K), p) - KB(t, T_{at}) + \max(X_{max}(t), K)V_t^-(\max(X_{max}(t), K))\) | \(\sum_{p=1}^M \left( L_t^+(t, X, p) - L_t^+(t, X_{max}(t), p) \right)\) if \(X_{max}(t) \ge K\) <br> \(+ KV_t^-(K) - X_{max}(0)V_t^-(X_{max}(0))\) if \(X_{max}(t) < K\) |
| # of assets \(N =\) | | 1 |
| Payoff dimension \(n =\) | | \(M\) |
| # of observation times \(M =\) | | \(M\) |
| Exercise dimension \(m =\) | | \(M\) |
| Asset index mapping \(i(t) =\) | | 1 |
| Time index mapping \(k(k) =\) | | \(k\) |
| | \(L_t^+(\cdot, \xi, p)\) | \(V_t^-(\xi)\) |
| Payoff powers \(\alpha\) | \(\alpha_j = \begin{cases} 1 & \text{if } j = p \\ 0 & \text{if } j \neq p \end{cases}\) | \(\alpha_j = 0\) |
| Sign matrix \(S\) | \(S_{ij} = 1\) | \(S_{ij} = -1\) |
| Indicator powers \(A\) | \(A_{i,j} = \begin{cases} 1 & \text{if } j = p \\ -1 & \text{if } l = j \neq p \\ 0 & \text{otherwise} \end{cases}\) | \(A_{i,j} = \begin{cases} 1 & \text{if } l = j \\ 0 & \text{otherwise} \end{cases}\) |
| Thresholds \(\alpha\) | \(a_i = \begin{cases} \xi & \text{if } l = p \\ 1 & \text{if } l \neq p \end{cases}\) | \(\xi\) |

Table 4.6 Inputs to calculate the price of a discretely monitored fixed strike maximum lookback options using the Skipper/Buchen formula. Option values are given by (4.73) for calls and analogously for puts.