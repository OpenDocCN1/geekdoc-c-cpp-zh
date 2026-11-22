members of their own class (but not, of course, on members of other classes). Since \( G_i(\lambda) \) is increasing in \( \lambda_i \), the external effect is nonnegative (positive if \( \lambda_i^* > 0 \)) and hence \( \delta_i^* \ge \delta_i^* > 0 \), if \( \lambda_i^* > 0 \)).

# ## 4.2.3 Socially Optimal Arrival Rates

Consider a flow allocation, \( \lambda = (\lambda_i, i \in M) \). The net benefit per unit time for class \( i \) is

\( B_i(\lambda) = U_i(\lambda_i) - \lambda_i G_i(\lambda) . \quad (4.22) \)

A socially optimal allocation of arrival rates \( \lambda^* = (\lambda_i^*, i \in M) \) to the classes is defined as one that maximizes the aggregate net benefit to all classes. It may thus be found by solving the following optimization problem:

\( (\mathbf{P}) \quad \max_{(\lambda_i \ge 0, i \in M)} \mathcal{U}(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda) \quad \text{s.t.} \quad \lambda_i \ge 0, \quad i \in M . \)

(Since tolls are simply transfer fees, they do not appear in the objective function for social optimality.)

A socially optimal allocation of arrival rates \( \lambda^* = (\lambda_i^*, i \in M) \) must satisfy the following **KKT** conditions, which are necessary for an optimal solution to Problem **(P)**: for all \( i \in M \),

\( U'_i(\lambda_i) \le G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda) ; \quad (4.23) \)
\( U'_i(\lambda_i) = G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda) , \text{if } \lambda_i > 0 . \quad (4.24) \)

# ## 4.2.3.1 Comparison of Socially Optimal and Toll-Free Individually Optimal Solutions

Comparing these equations to the equilibrium conditions for an individually optimal solution, we see that the individually optimal arrival rates will also be socially optimal if incoming customers of class \( i \) are charged a toll

\( \delta_i^* := \sum_{k \in M} \lambda_k^* \frac{\partial}{\partial \lambda_i} G_k(\lambda^*) . \)

As expected, the socially optimal toll for class \( i \) is just the *external effect* – the marginal increase in the total waiting cost incurred by all existing flows – of a marginal increase in the flow of class \( i \) (evaluated at the socially optimal flow allocation, \( \lambda^* \)). By charging this socially optimal toll at each resource, the facility operator can induce individually optimizing classes to behave in a socially optimal way, thereby making the Nash-equilibrium flow allocation for individual optimality coincide with a socially optimal solution.

**Remark 1** For this general model in which the waiting-cost functions, \( G_k(\lambda) \), and their partial derivatives may depend on the entire vector, \( \lambda = \)