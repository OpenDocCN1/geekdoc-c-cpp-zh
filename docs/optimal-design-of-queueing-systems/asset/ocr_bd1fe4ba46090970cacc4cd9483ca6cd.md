whose first derivative is given by

\( U'(\lambda) = U'(\lambda) - G(\lambda) - \lambda G'(\lambda) \).

Consider \(\mathcal{U}(\lambda(t))\), where \(\lambda(t)\) satisfies the differential equation (3.43). We have

\(\begin{aligned} \frac{d}{dt}\mathcal{U}(\lambda(t)) &= U'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t) \\ &= \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))] \right) \cdot \left( \frac{d}{dt}\lambda(t) \right) \\ &= \left( U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \right) \cdot \left( \frac{d}{dt}\lambda(t) \right) . \end{}\)

But the above argument showed that the quantity in the first parentheses on the r.h.s. of the last line of this equation is \(> 0, = 0, < 0\), respectively, if and only if the quantity in the second parentheses is \(> 0, = 0, < 0)\). Hence, the r.h.s. of the equation is strictly positive for all \(t\) (i.e., \(\mathcal{U}(\lambda(t))\) is strictly increasing over time), unless it equals zero, in which case \(\lambda(t)\) is a solution to the first-order conditions. It follows that the algorithm converges (with strictly increasing net utility) to the unique solution to the first-order conditions for social optimality.

The argument in the case of a fixed toll \(\delta\) (individual optimality) uses the transformed net utility function, \(\tilde{\mathcal{U}}(\cdot)\) (cf. Section 3.4.2) and proceeds along similar lines. We leave it to the reader to fill in the details.

# ## 3.6 Endnotes

# ### Section 3.2

As mentioned already, the material in this section is taken from Rump and Stidham [170], in which one may find proofs of the results. For a background on exponential smoothing, see Bails and Peppers [10]. Adaptive expectations are discussed more fully in Carter and Maddock [31]. This model of customer behavior is more general and less myopic than the model in Chapter 2 and in most flow-control studies in the literature on communication networks (cf. [97, 22, 30, 24, 25, 57, 56, 26, 58, 200, 119, 187, 70, 71]) which, using \(\omega = 1\), assume customers have static expectations. For a discussion of the classical supply-driven model in economics, see, e.g., Chiarella [39].

# ### Section 3.2.1

Following Friedman and Landsberg [70], if we assume linear waiting costs and bounded rewards (\(a < \infty\)) it is not hard to show that an equilibrium will be globally stable under adaptive expectations provided there is sufficient capacity. However, these assumptions make this result rather weak, as we have just established in Theorem 3.1 that a capacity \(\mu > \underline{\mu}\) will suffice in general.

For this special case, Stidham [187] and Friedman and Landsberg [70] studied the dynamics of the arrival rate \(\lambda^{(n)} = \Lambda F(\hat{\pi}^{(n)})\) under static expec-