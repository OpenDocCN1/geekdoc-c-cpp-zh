Then Problem (F_j) can be written equivalently as

max_{\{\lambda \ge 0\}} \mathcal{U}'(\lambda) - \lambda \tilde{G}_j(\lambda)

with \delta_k, k \neq j, fixed and \delta = U'(\lambda) - \tilde{G}_j(\lambda). This problem is in the same form as the facility optimization problem for a single facility (cf. Section 2.1.3 of Chapter 2). The KKT condition for \lambda > 0 to be optimal for this problem is

U'(\lambda) + \lambda U''(\lambda) = \tilde{G}_j(\lambda) + \lambda \tilde{G}'_j(\lambda)

In order for \lambda and \delta_j, j \in J, to constitute a Nash equilibrium for the competitive facility operators, this condition must hold simultaneously for all facilities j \in J. In particular, the r.h.s. of this equation must equal some constant, \alpha, which does not depend on j. This implies that

\alpha = \sum_{k \neq j} \delta_k + \sum_{k \in J} (G_k(\lambda_k) + \lambda_k G'_k(\lambda_k)), j \in J

so that \sum_{k \neq j} \delta_k must also be independent of j. This can be true only if the facility tolls, \delta_k, are the same at all facilities k \in J.

Let \xi := \sum_{k \in J} \delta_k, so that each \delta_k = \xi/n, where n is the total number of facilities. Thus the competitive facility optimization problem for queues in series can be solved by first solving the single-facility problem,

max_{\{\lambda \ge 0\}} \mathcal{U}'(\lambda) - \lambda \tilde{G}(\lambda)

where \tilde{G}(\lambda) := \sum_{k \in J} G_k(\lambda), and then setting \xi = U'(\lambda) - \tilde{G}(\lambda) and \delta_k = \xi/n, k \in J. It follows that in this case the competitive facility-optimal solution is also optimal for the cooperative problem. (The reverse is not true, inasmuch as any set of facility tolls, \delta_k, k \in J, such that \sum_{k \in J} \delta_k = \xi, is optimal for the cooperative problem.)

# 7.6 Endnotes

# Section 6.1.2.1

Much of the early research on optimal arrival rates and routing in single-class networks was done by researchers in the theory of road traffic flow. Wardrop [196] pointed out the distinction between social and individual optimization in this context. Indeed, in road traffic flow theory an individually optimal allocation of flows (traffic assignment) is typically referred to as a Wardrop equilibrium. An influential early reference is the book by Beckmann, McGuire, and Winsten [17]. Algorithms for numerical calculation of socially and individually optimal flow allocations were developed by Dafermos and colleagues in a series of papers beginning with [50]. For a comprehensive treatment of the mathematical theory of road traffic networks, see Sheffi [178]. Researchers in telecommunications recognized that the general model for allocation of flows in a network could also be applied to communication networks. Bertsekas and Gallager [20] is a good comprehensive reference for early