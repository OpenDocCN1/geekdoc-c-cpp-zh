As we shall see in later chapters, this type of congestion cost and its associated non-joint-convexity are not an anomaly but in fact are typical in queueing optimization models. As a result one must be very careful when applying classical economic analysis based on first-order optimality equations. It is not enough to simply assume that the values of the parameters are such that there exists a finite optimal solution in the interior of the feasible region, which then must satisfy the first-order conditions (because they are necessary for an interior maximum). We have seen in the present example that there may be no such interior optimal solution, no matter what the parameter values are. Moreover, there may be an easily identified solution to the first-order conditions which one is tempted to identify as optimal but which may in fact be far from optimal.

The literature contains a surprising number of examples in which these kinds of mistakes have been made.

# 1.4 Optimal Arrival Rates for a Two-Class System

Now suppose we have an M/M/1 queue in which there are two classes of customers. The service rate \(\mu\) is fixed but the arrival rates of the two classes (denoted \(\lambda_1\) and \(\lambda_2\)) are decision variables. Customers are served in order of arrival, regardless of class, so that the expected steady-state waiting time in the system is the same for both classes and is a function, \(W(\lambda)\), of the total arrival rate, \(\lambda := \lambda_1 + \lambda_2\). Recall that in the M/M/1 case \(W(\lambda)\) is given by

\(W(\lambda) = \frac{1}{\mu - \lambda}, \lambda < \mu; W(\lambda) = \infty, \lambda \ge \mu. \quad (1.18)\)

We shall assume a reward/cost model like that of Section 1.2, but with class-dependent rewards and waiting cost rates. Specifically, there is a reward \(r_i\) per entering customer of class \(i\), and a waiting cost \(h_i\) per unit time per customer of class \(i\) in the system. The objective is to maximize the steady-state expected net benefit per unit time:

\(\max_{\{\lambda_1, \lambda_2\}} B(\lambda_1, \lambda_2) = r_1\lambda_1 + r_2\lambda_2 - (\lambda_1 h_1 + \lambda_2 h_2)W(\lambda)\)
\(s.t. \quad \lambda_1 + \lambda_2 = \lambda\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

As in the single-class model considered in Section 1.2, if all rewards and costs accrue to the customers, a solution \((\lambda_1^*, \lambda_2^*)\) to this optimization problem will be _socially optimal_, in the sense of maximizing the aggregate net benefit accruing to the collective of all customers. Moreover, if potential customers of class \(i\) arrive according to a Poisson process with mean rate \(\Lambda_i \ge \mu\), then a socially optimal allocation can be implemented by admitting each class-\(i\) arrival with probability \(a_i^* = \lambda_i^*/\Lambda_i\).

The following Karush-Kuhn-Tucker (KKT) first-order conditions are _necessary_ for \((\lambda_1, \lambda_2, \lambda)\) to be optimal for this problem (see, e.g., Bazaraa et