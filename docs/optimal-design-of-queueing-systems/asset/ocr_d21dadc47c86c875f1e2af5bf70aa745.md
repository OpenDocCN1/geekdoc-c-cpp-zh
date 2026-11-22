which is strictly negative unless \( h_1 = h_2 \), that is, unless the classes are homogeneous with respect to their sensitivity to delay. In this case the conditions for joint convexity fail at _every_ point in the feasible region if the classes are heterogeneous, that is, if \( h_1 \neq h_2 \) (cf. Section 1.4.2 of Chapter 1).

Note that the only properties that we have assumed are that the waiting cost per customer for each class is an increasing, convex, and differentiable function of the sum of the flows, and that the waiting cost per unit time for each class is the product of the flow (number of customers arriving per unit time) and the waiting cost per customer. All these properties are weak and common in the literature. The assumption that each \( G_i(\cdot) \) is convex is simply an assumption that each class's marginal cost of waiting does not decrease as the total flow increases. As we have observed, this property holds in our canonical example: an \( M/GI/1 \) queue with linear waiting costs and \( FIFO \) queue discipline. In queueing terms, the relation – waiting cost per unit time \(\equiv\) (arrival rate) \(\times\) (waiting cost per customer) – is a special case of \( H = \lambda G \), the generalization of \( L = \lambda W \), which holds under weak assumptions. (See El-Taha and Stidham [60], Chapter 6. In the case of linear waiting cost, it just follows from \( L = \lambda W \) itself.)

As we noted, nonconvexity of the waiting-cost function may result in the objective function for the social optimization problem failing to be jointly concave. In the case of linear utility functions, the failure is immediate and universal: the objective function for social optimality is always nonconcave. Because of the attention given them in the literature and because they lead to class dominance, we shall study linear utility functions in detail in Section 4.5 below.

In general, when the objective function for social optimality is not jointly concave, the \( KKT \) (necessary) conditions may not be sufficient for a socially optimal allocation. There may be multiple solutions to these conditions, some of which may be saddle-points or local minima, rather than local, let alone global, maxima. In general joint concavity of the objective function depends on “how strictly concave” the \( U_i(\lambda_i) \) functions are. Section 4.6 exhibits examples of value functions for which joint concavity holds and examples for which it does not hold, all in the context of an \( M/M/1 \) queue with a linear waiting-cost function.

# 4.4.4 Facility Optimality

Now consider the system from the point of view of a facility operator whose goal is to choose class-dependent tolls, \( \delta_i, i \in M \), that will maximize revenue.

Proceeding as in the general model, we can find facility optimal arrival rates by solving the following problem, with \( \lambda_i, i \in M \), as only decision variables,

```
max
\(_{(\{\lambda_i \ge 0, i \in M\})} \sum_{i \in M} \lambda_i (U_i^c(\lambda_i) - G_i \sum_{k \in M} \lambda_k) ,\)
```