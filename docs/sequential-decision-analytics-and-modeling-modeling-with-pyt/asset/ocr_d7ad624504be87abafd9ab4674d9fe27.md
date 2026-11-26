This problem has to be solved subject to the constraints (9.1)-(9.7) for \(x_t\), and the following constraints for \(\tilde{x}_{tt'}\) for all \(t' = t+1, \dots, t+H\):

\(\tilde{R}_{tt', t+1} - (R_{tt'} - x_{tt'}^{rt} + \eta x_{tt'}^{wur} + \eta x_{tt'}^{gr} - x_{tt'}^{tg}) = 0, \quad (9.15)\)
\(\tilde{x}_{tt'}^{wt} + \tilde{x}_{tt'}^{gt} + \eta x_{tt'}^{ge} + \tilde{x}_{tt'}^{loss} \le f_t^L, \quad (9.16)\)
\(\tilde{x}_{tt'}^{wr} + \tilde{x}_{tt'}^{gr} \le \tilde{R}_{tt'}, \quad (9.17)\)
\(\tilde{x}_{tt'}^{wr} + \tilde{x}_{tt'}^{gr} \le \frac{1}{\eta}(R^{max} - \tilde{R}_{tt'}), \quad (9.18)\)
\(\tilde{x}_{tt'}^{wl} + \tilde{x}_{tt'}^{gl} \le f_t^W, \quad (9.19)\)
\(\tilde{x}_{tt'}^{wr} + \tilde{x}_{tt'}^{gr} \le u_t^{charge}, \quad (9.20)\)
\(\tilde{x}_{tt'}^{wl} + \tilde{x}_{tt'}^{gl} \le u_t^{discharge}, \quad (9.21)\)
\(\tilde{x}_{tt'} \ge 0. \quad (9.22)\)

These equations mirror the ones in the base constraints (9.1)-(9.7), with the only change that we use the lookahead variables such as \(\tilde{x}_{tt'}\), \(\tilde{R}_{tt'}\), and forecasts such as \(f_t^W\) instead of the actual wind \(W_t\).

The model described by Equations (9.12) - (9.22) is a relatively simple linear program, for which packages are now available in languages such as Matlab or python.

Lookahead policies such as \(X_t^{DLA}(S_t)\) are widely used in dynamic, time-varying problems such as this. They have to be solved on a rolling basis as we first illustrated in Figure 6.1 for our deterministic shortest path problem. For this reason, these are sometimes called “rolling horizon procedures” or “receding horizon procedures.” There is an entire field known as “model predictive control” which is based on these lookahead policies.

For applications such as this energy storage problem, the use of a deterministic lookahead model raises the concern that we are not accounting for uncertainties. For example, we might want to store extra energy in the battery to protect ourselves from a sudden drop in wind or a surge in prices on the grid.

# 9.4.2 Parameterized lookahead

There is a very simple way to address the problem that our deterministic lookahead does not handle uncertainty. What we need to do is to think