more graphically, the facility operator will find that profit is maximized by reserving service for the likes of Warren Buffett and Bill Gates and ignoring the rest of us.

We leave it to the reader to decide if this model is a realistic approximation of the behavior of service facilities in the real world. It is interesting to note that the Pareto distribution was introduced in the early twentieth century by Wilfred Pareto (Pareto [153]) as a model for the observed distribution of incomes in the population of an industrialized society. Modern economists have confirmed that income distributions continue to tend to be heavy tailed. If one makes a further (innocuous?) assumption – that the utility gained from a service is proportional to one’s income – then we have an empirical confirmation that the phenomenon,

$$\lim_{x \to \infty} x P(x) \to \kappa, 0 < \kappa \le \infty,$$

is at least plausible in the real world.

# 2.3.4 Discrete Reward Distributions: Multiple Reward Classes

A discrete reward distribution reflects the situation when the arriving customers are distinctly heterogeneous with respect to the value they place on being served. The extreme case is when they belong to a finite number of classes, with customers in the same class all sharing the same value and the values of different classes being distinct.

Multi-class queues are an important subject of research and worthy of a chapter to themselves (see Chapter 4). When the classes are heterogeneous with respect to their delay costs as well as their service values, then analysis is considerably more complicated and a separate treatment is called for. In particular, it is appropriate to consider priority disciplines, in which classes of customers that are more sensitive to delay receive preferential service. We shall deal with these issues at length in Chapter 4.

But when the customers of different classes are homogeneous with respect to delay costs and the queue discipline is FIFO (or, more generally, class independent), we can use the techniques which we have developed in this chapter, treating the system as a special case of our general model for a single-class queue, with an appropriately chosen value function, \(U(\lambda)\).

We begin by reconsidering the model with a piecewise linear concave, non-decreasing utility function, \(U(\lambda)\) (introduced above in Section 2.2.1), showing how such a utility function can arise from a multiclass GI/GI/1 queueing system.

Let \(r_1 < r_2 < ... < r_m, 0 = \nu_{m+1} < \nu_m < \nu_{m-1} < ... < \nu_1\), and suppose \(U(\lambda)\) takes the following (piecewise-linear) form:

```
U(\lambda) = r_m \lambda, 0 \le \lambda \le \nu_m
U(\lambda) = U(\nu_m) + r_{m+1}(\lambda - \nu_m), \nu_m \le \lambda \le \nu_{m-1}
:
```