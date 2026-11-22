![](bbox=[0.246, 0.082, 0.783, 0.385])

Figure 2.13 Graph of \(\tilde{\mathcal{U}}(\lambda)\): M/M/1 Queue with Pareto Reward Distribution (\(\alpha > 1\))

a system in which the customers are completely insensitive to congestion, a profit-maximizing facility operator will always set the arrival rate at or below \(\lambda_0\). In other words, a customer whose reward from being served is below a certain threshold will always be denied service, regardless of the waiting-cost function.

Figure 2.13 displays the graph of \(\tilde{\mathcal{U}}(\lambda)\) in the case of a steady-state M/M/1 queue with \(\Lambda = 400, \mu = 450\), a linear waiting cost with \(h = 500\), and a Pareto reward distribution with \(\kappa = 50\) and \(\alpha = 2\).

What is the significance of these results? Of course, in the real world, a reward distribution with infinite support, let alone a heavy tail, does not exist. But heavy-tailed distributions can be a useful way of capturing extreme situations, at least as a first approximation. Let us consider a facility that serves a population of customers whose rewards from being served follow a heavy-tailed distribution \(F\) satisfying

\(\lim_{x \to \infty} x F(x) = \infty .\)

Such a reward distribution has the property that, for a small fraction of the population (the *elite* customers, if you will), the value of the service provided is much larger than for the rest of the population. Confronted by such a situation, a profit-maximizing facility operator will find it possible to earn an extremely large profit by charging an extremely high admission fee, thereby restricting service to the elite customers and denying service to everyone else. As a result, the time interval between successive admissions of customers to the system will be extremely large, but the reward received when an elite customer arrives and is admitted will more than compensate for this long interval. To put it