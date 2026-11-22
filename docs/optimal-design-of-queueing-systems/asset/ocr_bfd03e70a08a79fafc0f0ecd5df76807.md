and \(\hat{\lambda}^*\), respectively. Then, since \(U'(\cdot)\) is nonincreasing and both \(\alpha(\lambda)\) and \(\bar{\alpha}(\lambda)\) are increasing, it follows that \(\lambda^* > \hat{\lambda}^*\).

That is, the socially optimal arrival rate decreases when the zero-cost link 5 is added to the network: adding capacity to the network actually results in fewer customers receiving service from the system under a socially optimal flow allocation.

Because of the special nature of the waiting-cost functions for this example, the marginal cost of the socially optimal allocation is simply a rescaled replica of the average cost of the individually optimal allocation: \(\bar{\alpha}(\lambda) = \bar{\pi}(2\lambda)\). Note that \(\bar{\alpha}(\lambda) \ge \bar{\pi}(\lambda)\) for all \(\lambda \ge 0\), with strict inequality for all \(\lambda\) except \(\lambda = 0\) and \(\lambda = 1\), where \(\bar{\alpha}(\lambda) = \bar{\pi}(\lambda)\).

Thus the present example is not a counterexample to the “folk theorem” that the marginal cost of the socially optimal solution is always at least as great as the average cost of the individually optimal solution, although it comes close, in that the two are equal at \(\lambda = 1\).

The next subsection uses a variant of the network which we used to illustrate Braess’s Paradox. In this example, the marginal cost of the socially optimal solution is actually strictly smaller than the average cost of the individually optimal solution. For the case of a variable total arrival rate, \(\lambda\), and a concave utility function, \(U(\lambda)\), this result leads to a counterexample to the folk theorem that the socially optimal arrival rate is never larger than the individually optimal arrival rate.

# 7.4.3 Example with \(\alpha(\lambda) < \bar{\alpha}(\lambda)\)

We use the same four-node graph as used in the illustration of Braess’s Paradox, with link 5 present. The cost functions on some of the links are different, however. (See Figure 7.3.) Specifically, we continue to assume that links 2 and 3 have the same, constant waiting-cost function, \(G_2(\nu) = G_3(\nu) = a \cdot \nu, \nu \ge 0\),

where \(a > 0\). The cost function on link 5 is now a linear function, \(G_5(\nu) = d \cdot \nu, \nu \ge 0\),

where \(d > 0\). Links 1 and 4 again have identical cost functions, but now \(G_1(\nu) = G_4(\nu) = f(\nu)\),

where \(f(\cdot)\) is an increasing, nonnegative function. For the moment we make no further assumptions about \(f(\cdot)\). We denote the marginal cost on these two links by \(\tilde{f}(\nu)\). That is, \(\tilde{f}(\nu) = f(\nu) + \nu f'(\nu)\).

The marginal costs on the five links are therefore given by \(\tilde{G}_1(\nu) = \tilde{f}(\nu)\),