informal motivation for this definition. (A formal justification in terms of the Nash equilibrium is contained in Section 2.3 on probabilistic joining rules.)

Suppose the current arrival rate is $\lambda$ and one must decide whether to increase it to $\lambda + \Delta$. Think of this decision from the perspective of the increment in flow, $\Delta$. An additional value per unit time, $U(\lambda + \Delta) - U(\lambda)$, will result from this increment in flow. On the other hand, the increment in flow will pay a price per unit time approximately equal to $\Delta \cdot \pi$. It will therefore be profitable for this increment in flow to add itself to the total flow if and only if

$U(\lambda + \Delta) - U(\lambda) \ge \Delta \cdot \pi .$

From this perspective, increments of flow will continue to add themselves to the total flow until an equilibrium, that is, a point of indifference, is reached, at which

$U(\lambda + \Delta) - U(\lambda) = \Delta \cdot \pi .$

Dividing both sides of this equality by $\Delta$ and letting $\Delta \to 0$ leads to (2.2).

Of course, this characterization depends on the assumption that the decision about increasing the flow is based on the benefits and costs to the increment in flow, without taking account of the effect of the increment on the costs incurred by the existing flow, $\lambda$. It is this effect – the _external effect_ – that must be considered in order to find a value of the arrival rate that is optimal from the perspective of the total flow, that is, from the perspective of the collective of all customers. We turn our attention to this _socially optimal_ flow in the next subsection.

# 2.1.2 Socially Optimal Arrival Rate

Now consider the decision problem of the system operator, who wishes to select an arrival rate that maximizes the average net benefit earned per unit time by the collective of all customers. We call such an arrival rate _socially optimal_. The problem is formulated as follows:

$$\max_{\lambda \ge 0} \mathcal{U}(\lambda) := U(\lambda) - \lambda G(\lambda) \quad (2.9)$$

(Since the toll is simply a transfer fee, it does not appear in the objective function for social optimality.)

The first-order necessary condition for an interior maximum is:

$$U'(\lambda) = G(\lambda) + \lambda G'(\lambda) \quad (2.10)$$

Let $\lambda^*$ denote the optimal arrival rate for this problem. The assumed concavity of $U(\lambda)$ and convexity of $H(\lambda) = \lambda G(\lambda)$ imply that the maximum net benefit occurs at $\lambda^* = 0$, if $U'(0) < G(0)$. Otherwise, $\lambda^*$ is the solution to the first-order necessary condition (2.10) and $\lambda^* \ge 0$.

Now suppose that the facility operator wishes to implement the socially optimal arrival rate by charging a toll and allowing the arriving customers, who are individual optimizers, to decide whether or not to enter the system.