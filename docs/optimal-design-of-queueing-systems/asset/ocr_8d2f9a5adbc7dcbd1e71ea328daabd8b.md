![](bbox=[0.15, 0.08, 0.85, 0.38])

Figure 2.21 \(\bar{U}(\lambda)\) for Example 3

# ## 2.4 Uniform Value Distribution: Stability

In this section we consider a system in which the value of service has a uniform distribution, \(F(r) = r/a, 0 \le r \le a, F(r) = 1, r > a\). In this case \(U'(\lambda) = a(1 - \lambda/\Lambda), 0 \le \lambda \le \Lambda\). The service facility is an \(M/M/1\) queue with linear delay cost.

The individually optimal arrival rate \(\lambda^e\) satisfies

\(U'(\lambda) = G(\lambda) + \delta,\)

which in this case reduces to

\(a(1 - \lambda/\Lambda) = h(\mu - \lambda) + \delta, \quad (2.29)\)

where \(\delta\) is the toll charged for admission. (We assume that \(\delta + h/\mu < a\). Otherwise no customer has an incentive to join the system.) Since \(a(1 - \lambda/\Lambda)\) is strictly decreasing and \(h/(\mu - \lambda)\) is strictly increasing in \(\lambda\), \(\lambda^e\) is the unique solution in \([0, \mu)\) to (2.29). We can interpret \(S(\lambda) := \delta \cdot h/(\mu - \lambda)\) and \(D(\lambda) := a(1 - \lambda/\Lambda)\) as supply and demand curves, respectively, so that \(\lambda^e\) is the point at which the supply and demand curves intersect, as illustrated in Figure 2.22. We can use (2.29) to derive an explicit expression for \(\lambda^e\) in terms of the problem parameters. First we note that (2.29) is equivalent to

\(a'(1 - \lambda/\Lambda') = h/(\mu - \lambda), \quad (2.30)\)

where \(a' := a - \delta\), and \(\Lambda' := [(a - \delta)/a]\Lambda\). Thus \(\lambda^e\) is a root of the quadratic equation

\(a'(\Lambda' - \lambda)(\mu - \lambda) = h\Lambda'.\)