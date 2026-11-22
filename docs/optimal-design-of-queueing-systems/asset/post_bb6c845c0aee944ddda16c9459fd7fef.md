
It follows that the stationary point (1.17) identified by the first-order conditions does not necessarily yield the global maximum net benefit. To gain further insight, let us evaluate \(B(\lambda, \mu)\) at this stationary point. Substituting the expressions from (1.17) into the formula for \(B(\lambda, \mu)\) and simplifying, we obtain (after simplifying)

\(\displaystyle B(\lambda, \mu) = -\frac{h \cdot c}{r - c} < 0 = B(0, 0).\)

So the proposed solution in fact yields a negative net benefit! It is therefore dominated by the point (0, 0) (do nothing) and we know that we can do even better than that when c < r.

To see how much better, let us examine the problem from a slightly different perspective. Define the traffic intensity \(\rho\) (as usual) by \(\rho := \lambda / \mu\) and rewrite the net benefit as a function of \(\lambda\) and \(\rho\):

\(\displaystyle \tilde{B}(\lambda, \rho) := r \cdot \lambda - \frac{h \cdot \rho}{1 - \rho} - \frac{c \cdot \lambda}{\rho}.\)

Now fix a value of \(\rho\) such that

\(\displaystyle \frac{c}{r} < \rho < 1.\)

Then we have

\(\displaystyle \tilde{B}(\lambda, \rho) = \lambda \cdot (r - \frac{c}{\rho}) - \frac{h \cdot \rho}{1 - \rho}.\)

The second term is constant and the first term is positive and can be made arbitrarily large by choosing \(\lambda\) sufficiently large. Thus \(B(\lambda, \rho) \to \infty\) as \(\lambda \to \infty\) and hence there is no finite optimal solution to the problem. Rather, one can obtain arbitrarily large net benefit by judiciously selecting large values of both \(\lambda\) and \(\mu\).

Of course these observations raise serious questions about the realism of our model. We shall address these questions later (in Chapter 5). In the meantime, we need to understand what went wrong with our approach based on finding a solution to the first-order optimality conditions.

As we saw, the net-benefit function in this model fails to be jointly concave because it contains a congestion-cost term that is proportional to \(L(\lambda, \mu)\), the expected steady-state number of customers in the system, which fails to be jointly convex. This congestion-cost term can be written as

\(\displaystyle h \cdot L(\lambda, \mu) = \lambda(h \cdot W(\lambda, \mu)),\)

where \(W(\lambda, \mu)\) is the expected steady-state waiting of a customer in the system. In other words, we have a congestion cost per unit time that takes the form

(no. customers arriving per unit time) \(\times\) (congestion cost per customer).

While the congestion cost per customer (in this case, \(h/(\mu - \lambda)\)) is jointly convex, the result of multiplying by \(\lambda\) is to destroy this joint convexity.

As we shall see in later chapters, this type of congestion cost and its associated non-joint-convexity are not an anomaly but in fact are typical in queueing optimization models. As a result one must be very careful when applying classical economic analysis based on first-order optimality equations. It is not enough to simply assume that the values of the parameters are such that there exists a finite optimal solution in the interior of the feasible region, which then must satisfy the first-order conditions (because they are necessary for an interior maximum). We have seen in the present example that there may be no such interior optimal solution, no matter what the parameter values are. Moreover, there may be an easily identified solution to the first-order conditions which one is tempted to identify as optimal but which may in fact be far from optimal.

The literature contains a surprising number of examples in which these kinds of mistakes have been made.

## 1.4 Optimal Arrival Rates for a Two-Class System

Now suppose we have an M/M/1 queue in which there are two classes of customers. The service rate \(\mu\) is fixed but the arrival rates of the two classes (denoted \(\lambda_1\) and \(\lambda_2\)) are decision variables. Customers are served in order of arrival, regardless of class, so that the expected steady-state waiting time in the system is the same for both classes and is a function, \(W(\lambda)\), of the total arrival rate, \(\lambda := \lambda_1 + \lambda_2\). Recall that in the M/M/1 case \(W(\lambda)\) is given by

\(W(\lambda) = \frac{1}{\mu - \lambda}, \lambda < \mu; W(\lambda) = \infty, \lambda \ge \mu. \quad (1.18)\)

We shall assume a reward/cost model like that of Section 1.2, but with class-dependent rewards and waiting cost rates. Specifically, there is a reward \(r_i\) per entering customer of class \(i\), and a waiting cost \(h_i\) per unit time per customer of class \(i\) in the system. The objective is to maximize the steady-state expected net benefit per unit time:

\(\max_{\{\lambda_1, \lambda_2\}} B(\lambda_1, \lambda_2) = r_1\lambda_1 + r_2\lambda_2 - (\lambda_1 h_1 + \lambda_2 h_2)W(\lambda)\)
\(\text{s.t. } \lambda_1 + \lambda_2 = \lambda\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

As in the single-class model considered in Section 1.2, if all rewards and costs accrue to the customers, a solution \((\lambda_1^*, \lambda_2^*)\) to this optimization problem will be _socially optimal_, in the sense of maximizing the aggregate net benefit accruing to the collective of all customers. Moreover, if potential customers of class \(i\) arrive according to a Poisson process with mean rate \(\Lambda_i \ge \mu\), then a socially optimal allocation can be implemented by admitting each class-\(i\) arrival with probability \(a_i^* = \lambda_i^*/\Lambda_i\).

The following Karush-Kuhn-Tucker (KKT) first-order conditions are _necessary_ for \((\lambda_1, \lambda_2, \lambda)\) to be optimal for this problem (see, e.g., Bazaraa et al. [16]):

\( r_i = h_i W(\lambda) + \delta \text{ and } \lambda_i > 0 \quad (1.19) \)
\(\text{or } r_i \le h_i W(\lambda) + \delta \text{ and } \lambda_i = 0 \quad (1.20)\)

for \( i = 1, 2 \), and

\(\lambda = \lambda_1 + \lambda_2 \quad (1.21)\)
\(\delta = (\lambda_1 h_1 + \lambda_2 h_2) W'(\lambda) \quad (1.22)\)

Now consider this system from the perspective of individual optimization. Suppose a fixed, arbitrary toll, \(\delta\), is charged to each entering customer. Each customer of class \( i \) takes \( W(\lambda) \) as given and chooses the probability \( a_i \) of joining to maximize

\( a_i \cdot (r_i - h_i W(\lambda) - \delta) + (1 - a_i) \cdot 0, a_i \in [0, 1] \)

In other words, a class-\( i \) customer who joins receives the net benefit, \( r_i - h_i W(\lambda) \), minus the toll, \(\delta\), paid for the use of the facility. A customer who balks receives (pays) nothing. Then it is easy to see that arrival rates, \( \lambda_i = a_i \cdot \Lambda_i \), that satisfy equations (1.19) and (1.20) will be individually optimal for the customers of both classes. Moreover, for the given toll \(\delta\), a solution to (1.19), (1.20), and (1.21) is a Nash equilibrium.

As expected, equation (1.22) reveals that the socially optimal toll is just the _external effect_, defined (as usual) as the marginal increase in the total delay cost incurred as a result of a marginal increase in the flow, \( \lambda \). By charging this socially optimal toll, the system operator can induce individually optimizing customers to behave in a socially optimal way, thereby making the Nash equilibrium allocation coincide with the socially optimal allocation \( (\lambda_1^*, \lambda_2^*, \lambda^*) \) (cf. Section 1.2).

### 1.4.1 Solutions to the Optimality Conditions: the M/M/1 Case

Let us now examine the properties of the solution(s) to the $KKT$ conditions, using the explicit expression (1.18) for \( W(\lambda) \) for an \( M/M/1 \) system. The problem of finding a socially optimal allocation of flows takes the form

\(\max_{\{\lambda_1, \lambda_2\}} r_1 \lambda_1 - \frac{h_1 \lambda_1}{\mu - \lambda_1 - \lambda_2} + r_2 \lambda_2 - \frac{h_2 \lambda_2}{\mu - \lambda_1 - \lambda_2}\)
\(\text{s.t. } \lambda_1 + \lambda_2 < \mu\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

Without loss of generality, we may assume that \(\mu = 1\). (Equivalently, measure flows in units of fraction of the service rate \(\mu\).) Let \( a := r_1/h_1, b := r_2/h_2, c := h_1/h_2 \). Then an equivalent form for the above problem is

\(\max_{\{\lambda_1, \lambda_2\}} c \left( a \lambda_1 - \frac{\lambda_1}{1 - \lambda_1 - \lambda_2} \right) + b \lambda_2 - \frac{\lambda_2}{1 - \lambda_1 - \lambda_2} \quad (1.23)\)
\(\text{s.t. } \lambda_1 + \lambda_2 < 1\)
