
the system, which is independent of the time unit. An example is a GI/GI/1 queue with interarrival times distributed as X (E[X] = 1) and service times distributed as Y (E[Y] = 1).

Another important - and perhaps surprising - property of such systems is that \(H(\lambda, \mu)\) is never jointly convex in \((\lambda, \mu)\), even when \(f(\rho)\) is convex in \(\rho\) and even though \(\lambda/\mu\) is convex in \(\lambda\) and convex in \(\mu\). This fact (proved in Lemma 5.1 below) complicates the analysis of the socially optimal solution when both the toll and the arrival rate (as well as the service rate) are decision variables (see Section 5.5), as there may be multiple solutions to the necessary KKT conditions.

### Lemma 5.1
Suppose \(H(\lambda, \mu) = f(\lambda/\mu)\), where \(f(\rho)\) is differentiable, convex, and strictly increasing in \(\rho, \rho \in [0, 1)\). Then \(H(\lambda, \mu)\) is differentiable, convex, and strictly increasing in \(\lambda\) and differentiable, convex, and strictly decreasing in \(\mu\). However, \(H(\lambda, \mu)\) is not jointly convex in \((\lambda, \mu)\).

### Proof
Let \(g(\lambda, \mu) := \lambda/\mu, 0 \le \lambda < \mu\). Then \(H(\lambda, \mu) = f(g(\lambda, \mu))\) and we have:

$$
\frac{\partial H}{\partial \lambda} = f' \cdot \frac{\partial g}{\partial \lambda}; \quad \frac{\partial^2 H}{\partial \lambda^2} = f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \lambda^2};
$$
$$
\frac{\partial H}{\partial \mu} = f' \cdot \frac{\partial g}{\partial \mu}; \quad \frac{\partial^2 H}{\partial \mu^2} = f'' \cdot \left( \frac{\partial g}{\partial \mu} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \mu^2};
$$
$$
\frac{\partial^2 H}{\partial \lambda \partial \mu} = f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right) \left( \frac{\partial g}{\partial \mu} \right) + f' \cdot \frac{\partial^2 g}{\partial \lambda \partial \mu}
$$

where

$$
\frac{\partial g}{\partial \lambda} = \frac{1}{\mu} \ge 0, \quad \frac{\partial^2 g}{\partial \lambda^2} = 0
$$
$$
\frac{\partial g}{\partial \mu} = -\frac{\lambda}{\mu^2} \le 0, \quad \frac{\partial^2 g}{\partial \mu^2} = \frac{2\lambda}{\mu^3} \ge 0,
$$
$$
\frac{\partial^2 g}{\partial \lambda \partial \mu} = -\frac{1}{\mu^2}.
$$

Thus, \(g(\lambda, \mu) = \lambda/\mu\) is convex in \(\lambda\) and convex in \(\mu\), but not jointly convex in \((\lambda, \mu)\), because

$$
\left( \frac{\partial^2 g}{\partial \lambda^2} \right) \left( \frac{\partial^2 g}{\partial \mu^2} \right) - \left( \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2 = -\frac{1}{\mu^4} < 0. \tag{5.1}
$$

Moreover,

$$
\frac{\partial H}{\partial \lambda} > 0, \quad \frac{\partial^2 H}{\partial \lambda^2} \ge 0,
$$
$$
\frac{\partial H}{\partial \mu} < 0 \quad \frac{\partial^2 H}{\partial \mu^2} \ge 0.
$$

Hence, \(H(\lambda, \mu)\) is strictly increasing and convex in \(\lambda\) and strictly decreasing and convex in \(\mu\). Moreover,

$$
\Delta := \left( \frac{\partial^2 H}{\partial \lambda^2} \right) \left( \frac{\partial^2 H}{\partial \mu^2} \right) - \left( \frac{\partial^2 H}{\partial \lambda \partial \mu} \right)^2
= \left( f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \lambda^2} \right) \left( f'' \cdot \left( \frac{\partial g}{\partial \mu} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \mu^2} \right)
- \left( f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right) \left( \frac{\partial g}{\partial \mu} \right) + f' \cdot \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2
= (f'' \cdot f') \left[ \left( \frac{\partial g}{\partial \lambda} \right)^2 \frac{\partial^2 g}{\partial \mu^2} - 2 \left( \frac{\partial g}{\partial \mu} \right) \left( \frac{\partial g}{\partial \lambda} \right) \frac{\partial^2 g}{\partial \lambda \partial \mu} + \frac{\partial^2 g}{\partial \lambda^2} \left( \frac{\partial g}{\partial \mu} \right)^2 \right] +
(f')^2 \left[ \left( \frac{\partial^2 g}{\partial \lambda^2} \right) \left( \frac{\partial^2 g}{\partial \mu^2} \right) - \left( \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2 \right] .
$$

The first term in brackets equals zero, whereas the second term in brackets equals \(-1/\mu^2 < 0\) (cf. (5.1)). Thus, \(H(\lambda, \mu)\) fails the condition for joint convexity at all points, \((\lambda, \mu), 0 \le \lambda < \mu\).

Note that it is the failure of the function \(g(\lambda, \mu) = \lambda/\mu\) to be jointly convex that leads to \(H(\lambda, \mu)\) failing to be jointly convex, regardless of the properties of the function \(f(\rho)\).

## 5.2 Models with Fixed Toll and Fixed Arrival Rate

The model we study in this section is a generalization of the model introduced in Section 1.1 of the introductory chapter. The arrival rate, \(\lambda\), and the toll, \(\delta\), are both fixed (\(\lambda > 0, \delta \ge 0\)), and the service rate \(\mu\) is a decision variable. As usual, the solution to the decision problem depends on who is making the decision and what costs and benefits are taken into account. Since the arrival rate \(\lambda\) is fixed, so is the gross utility, \(U(\lambda)\), received per unit time by all customers. The relevant economic factors are thus the service-cost rate \(c(\mu)\) and the waiting cost \(G(\lambda, \mu)\).

### 5.2.1 Individual Optimality

Since the arrival rate and toll are fixed, the criterion of individual optimality is not relevant in the present context. (Later, however, we shall discuss how the case of a fixed arrival rate and fixed toll can arise as a special case of a problem with fixed toll and variable arrival rate and individually optimizing customers, through appropriate choice of the utility function, \(U(\lambda)\). See Section 5.4.1.)

### 5.2.2 Social Optimality

When the decision criterion is social optimality, the objective function, to be minimized, is given by

\( C(\mu) := c(\mu) + \lambda G(\lambda, \mu), \mu \ge 0 . \)

That is, \( C(\mu) \) measures the expected steady-state total cost per unit time, when service rate \( \mu \) is chosen. Under our basic convexity and differentiability assumptions, it follows that \( C(\mu) \) is convex and differentiable in \( \mu > \lambda \) and that \( C(\mu) \rightarrow \infty \) as \( \mu \downarrow \lambda \) and \( \mu \uparrow \infty \). Therefore, the first-order optimality condition, \( C'(\mu) = 0 \), is both necessary and sufficient for \( \mu \) to be socially optimal. In other words, the socially optimal service rate, \( \mu^* \), is the unique solution in \( (\lambda, \infty) \), to the equation

\( C'(\mu) = c'(\mu) + \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 . \quad (5.2) \)

### 5.2.2.1 Example: Simple Linear-Cost Model

Consider again the simple linear-cost model introduced in Section 1.1 of Chapter 1, in which we have an \( M/M/1 \) queue with fixed arrival rate \( \lambda \) and variable service rate \( \mu \). In this model the service-cost rate is linear in the service rate,

\( c(\mu) = c \cdot \mu, \mu \ge 0 ,\)

and the waiting cost per customer is linear in the time spent in the system, so that

\( G(\lambda, \mu) = \frac{h}{\mu - \lambda}, 0 \le \lambda < \mu . \)

Then

\( C(\mu) = c \cdot \mu + h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) ,\)

and the optimization problem takes the form:

\( \min_{\mu > \lambda} C(\mu) = \min_{\mu > \lambda} \left\{ c \cdot \mu + h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) \right\} . \quad (5.3) \)

In this case equation (5.2) takes the form,

\( C'(\mu) = c - h \left( \frac{\lambda}{(\mu - \lambda)^2} \right) = 0 . \quad (5.4) \)

This yields the following expression for the unique socially optimal value of the service rate, \( \mu^* \):

\( \mu^* = \lambda + \sqrt{\frac{\lambda h}{c}} . \quad (5.5) \)

### 5.2.3 Facility Optimality

When the decision criterion is facility optimality, the decision maker (facility operator) wants to maximize the following objective function:

\(\lambda\delta - c(\mu) \).

Since both \(\lambda\) and \(\delta\) are fixed, so is the gross revenue, \(\lambda\delta\), earned by the facility. Thus there is no incentive for the facility operator to increase the service rate \(\mu\). In fact, the facility operator can increase net revenue by decreasing \(\mu\), subject to the feasibility constraint, \(\mu > \lambda\). Thus, there is no attainable optimal value of \(\mu\). Rather, the objective function is bounded above by \(\lambda\delta\) and the decision maker can come arbitrarily close to attaining this upper bound by choosing \(\mu\) arbitrarily close to \(\lambda\).

Obviously this is not a particularly interesting or realistic model, inasmuch as it leads to counterintuitive behavior – behavior that can result in arbitrarily large waiting costs, \(\lambda G(\lambda, \mu)\), since \(G(\lambda, \mu) \rightarrow \infty\) as \(\mu \downarrow \lambda\).

## 5.3 Models with Variable Toll and Fixed Arrival Rate

The model we study in this section has a fixed arrival rate, \(\lambda > 0\), and a variable toll, \(\delta \ge 0\). As usual, the service rate \(\mu\) is a decision variable. Once again, the solution to the decision problem depends on who is making the decision and what costs and benefits are taken into account. As with the model of the previous section, since the arrival rate \(\lambda\) is fixed, so is the gross utility, \(U(\lambda)\), received per unit time by all customers. The relevant economic factors are thus the service-cost rate \(c(\mu)\) and the waiting cost \(G(\lambda, \mu)\).

### 5.3.1 Individual Optimality

Since the arrival rate is fixed, the criterion of individual optimality is again not relevant.

### 5.3.2 Social Optimality

When the decision criterion is social optimality, the objective function, to be minimized, is given by

\(C(\mu) := c(\mu) + \lambda G(\lambda, \mu) \).

The toll does not appear in this objective function and thus is irrelevant to social optimality. (One could argue that in this case the decision maker should set the toll equal to zero, since there is no economic benefit to the aggregate of all customers from charging a positive toll.) It follows that the analysis of the previous section still applies and the socially optimal service rate, \(\mu^*\), is the unique solution in \((\lambda, \infty)\) to the equation

\(C'(\mu) = c'(\mu) + \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 \).
