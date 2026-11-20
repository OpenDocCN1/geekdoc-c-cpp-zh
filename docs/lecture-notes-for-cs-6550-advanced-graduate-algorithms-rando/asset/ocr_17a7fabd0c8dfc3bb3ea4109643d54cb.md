What if each $M \in U(G)$ has a weight $w(M) > 0$ and we want $\pi(M) = \frac{w(M)}{Z}$ where $Z = \sum_M w(m)$

Change (5) to:

Set $X_{t+1} = X'$ with prob $\min\{1, \frac{w(X')}{w(X_{t+1})}\}$

This is the Metropolis filter & can easily check that $\pi(m)P(m, m') = \pi(m')P(m', m)$ for this

For example, if edges have weights $\chi(e) > 0$ and we can assign $w(m) = \chi(m) = \Pi_{e \in m} \chi(e)$.