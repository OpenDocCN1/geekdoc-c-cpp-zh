be unable to exactly recover market prices for more than a handful of strikes. Further, there will actually potentially multiple solutions, or multiple densities that fit a set of options prices. As a result, we can use additional criteria, such as smoothness, in order to choose between the solutions that match market prices.

This under-determined nature of the problem is important and enables us to use the extra dimensionality to provide structure to the problem and avoid some of the issues with implementing Breeden-Litzenberger in practice. It also enables us to formulate our optimization differently. Instead of treating the options prices in the objective function, we can treat them as constraints. These may be equality constraints, or we may choose to formulate them as inequality constraints to take into account each option's bid-offer spread.

The natural question then, is what would we choose to be the objective function if we were to pursue this approach. In this approach, with equality options pricing constraints, we have:

\(\bar{p}_{\min} = \min_P \left\{ \sum_i g(p_i(S_{\tau_i})) \right\}\) (12.13)

with the following constraints:

\(p_i > 0 \quad \forall p_i\) (12.14)

\(\sum_i p_i = 1\) (12.15)

\(\hat{c}(\tau_j, K_j) = c_{\tau_j, K_j} \quad \forall j\) (12.16)

Of course, the remaining question would be which function \(g(p_i(S_{\tau_i}))\) should we use as our objective function, given that the constraints ensure that we match market prices and have a valid probability density function. In particular, \(g(p_i(S_{\tau_i}))\) should help us choose among the multiple potential solutions to our under-determined problem. The choice of which of the potential solutions is best is somewhat subjective, as they all perfectly fit the supplied market data. It may be defined as the smoothest density, in which case we would incorporate a term that penalizes curvature, or could be defined as a term which measures distance to a prior, economically appealing distribution. In practice, whichever approach we use, the \(g(p_i)\) term imposes some preferred structure to the density, although we allow that structure to be overridden to match market prices.

While the main purpose of the function \(g(p_i)\) is to provide structure and help us choose between many possible solutions to our problem, it also makes sense to choose a function that has appealing characteristics for optimization problems. Most fundamentally, it would be desirable to choose a convex function for \(g(p_i)\), as this would ensure our optimization problem has a unique minimum.5

5Also notice, that when we do this, the pricing constraints are linear with respect to the probabilities. This is another important property and makes the optimization problem more tractable.