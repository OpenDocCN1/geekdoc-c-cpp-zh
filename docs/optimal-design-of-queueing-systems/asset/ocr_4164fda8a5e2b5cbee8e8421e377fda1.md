![](bbox=[0.15, 0.08, 0.85, 0.38])

Figure 2.23 An Unstable Equilibrium

If \(\lambda_{n+1} = \lambda_n\), then \(\lambda_n = \lambda^*\) and the individually optimal arrival rate has been attained. Otherwise, the process repeats itself, with \(n\) replaced by \(n + 1\). If \(\lambda_n \rightarrow \lambda^*\) as \(n \rightarrow \infty\), for every starting value \(\lambda_0, 0 \le \lambda_0 \le \lambda^*\), then we call the individually optimal arrival rate \(\lambda^*\) stable. Otherwise, it is called *unstable*. (In economic theory and the theory of dynamical systems, our definition of stability corresponds to *global stability*. By contrast, *local stability* would refer to the situation where convergence occurs only for \(\lambda_0\) in some neighborhood of \(\lambda^*\). Our next result, however, shows that \(\lambda_n\) converges to \(\lambda^*\) for some \(\lambda_0\) if and only if it converges to \(\lambda^*\) for every \(\lambda_0, 0 \le \lambda_0 \le \Lambda\). That is, local stability and global stability coincide for our problem.)

The following theorem is proved in Stidham [187].

# **Theorem 2.8** The individually optimal arrival rate \(\lambda^*\) is stable if and only if \(\mu > \Lambda' = [(a - \delta)/a]\Lambda\).

Hence, for any starting value \(\lambda_0\), when \(\mu < \Lambda'\) the sequence \(\{\lambda_n, n \ge 0\}\) diverges (Figure 2.23), whereas when \(\mu > \Lambda'\), the sequence \(\{\lambda_n, n \ge 0\}\) converges to \(\lambda^*\), as illustrated in Figure 2.24. The “cobweb” diagrams of Figures 2.23 and 2.24 are familiar from microeconomic theory, but this sort of analysis has not often been applied to queueing models.

An application of Theorem 2.8 is that a service facility may not have a stable individually optimal arrival rate if the service capacity \(\mu\) is too low relative to the “adjusted” maximal arrival rate, \(\Lambda' = [(a - \delta)/a]\Lambda\). Put another way, a particular service capacity \(\mu\) may give rise to a stable individually optimal arrival rate when the toll \(\delta\) is high, but not when it is low.

In our discussion so far, we have allowed the toll \(\delta\) to be arbitrary (subject