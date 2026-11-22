
version, versus indirectly in the second version by basing the predicted price on the predicted arrival rate, which is calculated by smoothing. Of course, in the extreme case when \(\omega = 1\) (no smoothing), the two versions are equivalent.

In each of these variants, the prediction of a variable (price or arrival rate) is formed by smoothing the differences between the actual and predicted values of the variable in question. In the original version,

\(\hat{\pi}^{(n+1)} - \hat{\pi}^{(n)} = \omega(\pi^{(n)} - \hat{\pi}^{(n)}) .\) (3.25)

In the second version,

\(\hat{\lambda}^{(n+1)} - \hat{\lambda}^{(n)} = \omega(\lambda^{(n)} - \hat{\lambda}^{(n)}) .\) (3.26)

In the original version, for example, the effect of the smoothing is to increase (decrease) the predicted price in proportion to the amount by which the actual price is larger than (smaller than) the predicted price, and similarly for the second version (with price replaced by arrival rate).

An alternative is to let the change in the predicted price be proportional to the discrepancy between the predicted and actual values of the arrival rate:

\(\hat{\pi}^{(n+1)} - \hat{\pi}^{(n)} = \omega(\hat{\lambda}^{(n)} - \lambda^{(n)}) ,\) (3.27)

where in this context

\(\hat{\pi}^{(n)} = G(\hat{\lambda}^{(n)}) + \delta ,\)
\(\lambda^{(n)} = \lambda(\hat{\pi}^{(n)}) .\)

That is, \(\lambda^{(n)}\), the actual arrival rate, is the arrival rate that results from the predicted price \(\hat{\pi}^{(n)}\), while \(\hat{\lambda}^{(n)}\), the predicted arrival rate, is the unique value of \(\lambda\) that would generate a price equal to the predicted price \(\hat{\pi}^{(n)}\). In other words, it is the arrival rate that is consistent (from the point of view of individual optimization) with the price prediction \(\hat{\pi}^{(n)}\).

Note that in this smoothing the predicted price increases (decreases) at stage \(n+1\) if the actual arrival rate is less than (greater than) the predicted arrival rate at stage \(n\). This is consistent with the inverse relationship between the price and the arrival rate.

Similarly, one could let the change in the predicted arrival rate be proportional to the discrepancy between the predicted and actual values of the price:

\(\hat{\lambda}^{(n+1)} - \hat{\lambda}^{(n)} = \omega(\hat{\pi}^{(n)} - \pi^{(n)}) ,\) (3.28)

where in this context

\(\pi^{(n)} = G(\hat{\lambda}^{(n)}) + \delta ,\)
\(\hat{\lambda}^{(n)} = \lambda(\hat{\pi}^{(n)}) .\)

That is, \(\pi^{(n)}\), the actual price, is the price that results from the predicted arrival rate, \(\hat{\lambda}^{(n)}\) (which, in this setting, is the arrival chosen by the individually optimizing customers at stage \(n\)), while \(\hat{\pi}^{(n)}\) is the unique value of \(\pi\) that would generate an arrival rate equal to the predicted arrival rate \(\hat{\lambda}^{(n)}\). In other words, it is the price that is consistent (from the point of view of individual optimization) with the customers' choice, \(\lambda = \lambda^{(n)}\).

Similarly to the previous variant, the predicted arrival rate increases (decreases) at stage \(n+1\) if the actual price is less (greater than) the predicted price at stage \(n\).

Note that (3.28) is equivalent to

\(\hat{\lambda}^{(n+1)} - \lambda^{(n)} = \omega \left( U'(\hat{\lambda}^{(n)}) - [G(\hat{\lambda}^{(n)}) + \delta] \right), \quad (3.29)\)

since \(U'(\hat{\lambda}^{(n)}) = \bar{\pi}^{(n)}\). Thus we see that in this variant the predicted arrival rate increases (decreases) at stage \(n+1\) if the marginal value is greater than (less than) the full price at stage \(n\), in other words, if the demand curve, \(D(\lambda) = U'(\lambda)\), lies above (below) the supply curve, \(S(\lambda) = G(\lambda) + \delta\), at \(\lambda = \hat{\lambda}^{(n)}\).

## 3.4 Continuous-Time Dynamic Adaptive Algorithms

In the dynamic algorithms discussed so far in this chapter, (predicted) arrival rates and prices change at discrete points in time and their evolution is governed by difference equations. As we have indicated, such algorithms may provide a model for systems in which users make decisions about system parameters such as arrival rates and tolls on a time scale which is significantly longer than the time scale on which the queue lengths and waiting times evolve. In particular, they may be an appropriate model for systems in which a steady state is reached (at least approximately) between successive adjustments to the system parameters.

By contrast, when parameter adjustments can take place on the same time scale as the evolution of the measures of congestion, continuous-time dynamic algorithms may be appropriate. They are the subject of this section.

We assume the same basic model as in our discussion of discrete-time algorithms and we review here for the reader's convenience. The arrival rate \(\lambda\) is a decision variable and the feasible region for \(\lambda\) is a given set \(A \subseteq [0, \infty)\). Unless otherwise noted, we assume that \(A = [0, \infty)\). There is a utility function, \(U(\lambda)\), which measures the average gross value received per unit time by entering customers as a function of the arrival rate \(\lambda\).

For a given \(\lambda\), \(G(\lambda)\) denotes the average waiting cost of a job. In addition to incurring the waiting cost \(G(\lambda)\), an entering customer may have to pay an admission fee (or toll) \(\delta\). The sum of the toll and the waiting cost \(-\delta + G(\lambda)\) - constitutes the full price of admission.

As usual, our basic model will assume individually optimizing customers. Socially or facility optimal solutions may be implemented by charging entering customers an appropriate toll. Recall the Nash equilibrium conditions for an individually optimal solution:

\(U'(\lambda) \le G(\lambda) + \delta ; \quad (3.30)\)
\(U'(\lambda) = G(\lambda) + \delta, \text{ if } \lambda > 0 . \quad (3.31)\)

Now suppose the arrival rate and toll evolve in continuous time. Let \(\lambda(t)\) denote the arrival rate at time \(t \ge 0\). Let \(\delta(t)\) denote the toll charged per entering customer at time \(t \ge 0\). Let \(\omega\) be a positive constant. Consider the differential equation

\(\frac{d}{dt}\lambda(t) = \omega \left( U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \right). \quad (3.32)\)

We interpret (3.32) as follows. The facility operator charges a toll \(\delta(t)\) per entering customer. Equation (3.32) corresponds to a rate-control algorithm in which the flow is adjusted in proportion to the current difference between the marginal utility and the full price (the waiting cost plus the toll) of entering the system. If this difference is positive (that is, if the marginal utility exceeds the full price), then the flow is increased; if negative then the flow is decreased. (If the current value of \(\lambda(t)\) is zero, it is understood that the rate-control algorithm keeps this flow at zero in the latter case rather than reducing it further and making it negative.)

It is therefore reasonable to conjecture that this algorithm will converge to a value of \(\lambda\) satisfying the Nash equilibrium conditions, (3.30), (3.31), provided that \(\delta(t) \to \delta\).

Note that this version of the continuous-time dynamic algorithm is the continuous-time analogue of the fourth variant of the discrete-time algorithm (cf. (3.29)) governed by the difference equations,

\(\hat{\lambda}^{(n+1)} - \hat{\lambda}^{(n)} = \omega \left( U'(\hat{\lambda}^{(n)}) - [G(\hat{\lambda}^{(n)}) + \delta] \right),\)

In the continuous-time setting, however, we are allowing the toll to be time varying and we are eliminating the “hat” on the arrival rate, even though it is approximate to think of \(\lambda(t)\) as a predicted arrival rate, in the sense that it is a prediction (or estimate) of an equilibrium arrival rate.

The stability analysis of the dynamic algorithm in the continuous-time case differs somewhat from the discrete-time case in both the analysis and the results. In particular, we shall see that, in contrast to the discrete-time case, chaotic behavior cannot occur in continuous time.

The specific behavior of the algorithm depends on how we choose the toll \(\delta(t)\). If \(\delta(t) = \delta\) (fixed toll), then we shall see that the algorithm converges to the individually optimal arrival rate associated with the fixed toll \(\delta\). If we choose \(\delta(t)\) equal to the external effect at time \(t\), the algorithm converges (not surprisingly) to the socially optimal arrival rate. Finally, we show that the algorithm converges to a solution to the optimality conditions for the facility optimization problem when \(\delta(t)\) is equal to the dynamic counterpart of the facility optimal toll. In this case, however, since there may be more than one solution to the optimality conditions, the algorithm might not converge to the global optimum for the facility optimization problem.

We shall find it convenient to consider the case of social optimization first, since the cases of individual and facility optimization are both analyzed by
