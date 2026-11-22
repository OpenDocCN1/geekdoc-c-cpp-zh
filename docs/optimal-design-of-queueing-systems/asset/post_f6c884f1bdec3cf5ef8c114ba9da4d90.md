
$k \neq i$. Hence, the total waiting cost per unit time, $\sum_{k \neq i} \lambda_k G_k(\lambda)$, strictly decreases as $\lambda_i \to 0$. Meanwhile, the sum, $\sum_{k \neq i} \lambda_k U'_k(\lambda_k)$ remains constant, but $\lambda_i U'_i(\lambda_i) \to \infty$ as $\lambda_i \to 0$. Therefore, $U(\lambda) \to \infty$ as $\lambda_i \to 0$ while $\lambda_k, k \neq i$, remain fixed.

Note that, if there are several classes $i$ such that $\lim_{\lambda_i \to 0} \lambda_i U'_i(\lambda_i) = \infty$, then the facility operator may pursue this strategy for each such class.

## 4.3 General Multiclass Model: Dynamic Algorithms

We now turn our attention to the application of dynamic adaptive algorithms to multiclass queueing facilities. We introduced dynamic adaptive algorithms in the context of a single-class queueing facility in Chapter 3. The extension of these algorithms to multiclass facilities involves a number of intricacies, but the basic concepts carry over with few changes. We shall consider continuous-time algorithms only, leaving to the reader the extension of discrete-time algorithms to the multiclass model.

### 4.3.1 Continuous-Time Dynamic Algorithms

As usual, our starting point is the basic model with individually optimizing customers. Class-starting, socially optimal, or facility optimal solutions may then be implemented by charging entering customers an appropriate toll.

Recall the equilibrium conditions for an individually optimal solution ($i \in M$):
\( U'_i(\lambda_i) \le G_i(\lambda) + \delta_i ; \) (4.27)
\( U'_i(\lambda_i) = G_i(\lambda) + \delta_i , \text{ if } \lambda_i > 0 . \) (4.28)

Now suppose the arrival rates and tolls evolve in continuous time. For each \( i \in M \), let \( \lambda_i(t) \) denote the arrival rate for class \( i \) and \( \delta_i(t) \) the toll charged to each entering customer of class \( i \) at time \( t \ge 0 \). Let \( \omega_i \) be a positive constant. The vector of arrival rates at time \( t \) is \( \lambda(t) = (\lambda_i(t), i \in M) \). Consider the system of differential equations

\( \frac{d}{dt}\lambda_i(t) = \omega_i [U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \delta_i(t)]] , \quad i \in M . \) (4.29)

We interpret (4.29) as follows. The facility operator charges a toll \( \delta_i(t) \) per entering customer of class \( i \) at time \( t \). Equation (4.29) corresponds to a rate-control algorithm in which the arrival rate for each class \( i \) is adjusted in proportion to the current difference between the marginal utility and the full price (the waiting cost plus the toll) of entering the system for class \( i \). If this difference is positive (that is, if the marginal utility exceeds the full price), then the flow is increased; if negative then the flow is decreased. (As usual, if the current value of \( \lambda_i(t) \) is zero and the r.h.s. of the differential equation is negative, it is understood that the rate-control algorithm keeps this flow at zero rather than reducing it further and making it negative.)

It is therefore reasonable to conjecture that this algorithm will converge to a value of \(\lambda = (\lambda_i, i \in M)\) satisfying the Nash equilibrium conditions, (4.27), (4.28), provided that \(\delta_i(t) \to \delta_i\), for each \(i \in M\). The specific behavior of the algorithm depends on how we choose the tolls, \(\delta_i(t), i \in M\). If \(\delta_i(t) = \delta_i, i \in M\) (fixed tolls), then the algorithm converges to the individually optimal arrival rate vector, \(\lambda^*\), associated with the fixed tolls, \(\delta_i, i \in M\). On the other hand, if we choose the \(\delta_i(t)\) equal to the appropriate tolls for class optimality, social optimality, or facility optimality, then the algorithm converges (not surprisingly) to a class-optimal, socially optimal, or facility optimal vector of arrival rates, respectively. These assertions are proved in the following four sections, using the properties of optimal solutions established in Section 4.2.

### 4.3.1.1 Algorithm with Fixed Toll: Individual Optimality

Consider the dynamical system governed by the differential equation (4.29), but now suppose that the toll charged each entering customer of class \(i\) is a fixed quantity, \(\delta_i, i \in M\). The system of differential equations is now

\( \frac{d}{dt}\lambda_i(t) = \omega_i(U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \delta_i]), \quad i \in M . \quad (4.30) \)

A stationary point \(\lambda\) of this system, at which the r.h.s. of each of the differential equations (4.30) equals zero (or is less than or equal to zero, if \(\lambda_i = 0\)), satisfies (4.27), (4.28), and is therefore a Nash equilibrium for individually optimizing customers when entering customers of class \(i\) are charged the toll \(\delta_i, i \in M\). By Theorem 4.1, this equilibrium solution is unique under Assumption 1.

Recall that we proved Theorem 4.1 by constructing a class-optimization problem with the same optimality conditions as the individual optimization problem. The same construction allows us to conclude that the dynamic algorithm (4.30) converges globally to the unique equilibrium solution for the individual optimization problem. (In the next section we shall prove global convergence in the class optimization problem.) Thus we have the following theorem.

> **Theorem 4.4** Under Assumption 1, the dynamic algorithm (4.30) converges globally to the unique solution to the equilibrium conditions (4.14), (4.15), which characterize the vector \(\lambda^*\) of individually optimal arrival rates.

### 4.3.1.2 Algorithm with Time-Varying Toll: Class Optimality

Consider the dynamical system governed by the differential equation (4.29), and suppose that each entering customer of class \(i\) is charged a time-varying toll

\( \delta_i(t) = \frac{\partial}{\partial \lambda_i} G_i(\lambda(t)) + \delta_i , \quad i \in M \)

where the \(\delta_i, i \in M\), are given, fixed tolls. The system of differential equations is now

\( \frac{d}{dt}\lambda_i(t) = \omega_i \left[ U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \frac{\partial}{\partial \lambda_i} G_i(\lambda(t)) + \delta_i] \right], i \in M . \quad (4.31) \)

Recall that by Theorem 4.2 there is a unique class-optimal solution under Assumptions 3 and 4, which satisfies the equilibrium conditions, (4.19) and (4.20). Using equation (4.18) we can rewrite these conditions equivalently as

\( \frac{\partial}{\partial \lambda_i} B_i(\lambda) \le 0 , \quad (4.32) \)

\( \frac{\partial}{\partial \lambda_i} B_i(\lambda) = 0 . \text{if } \lambda_i > 0 \quad (4.33) \)

We can similarly rewrite the dynamical system (4.31) equivalently as

\( \frac{d}{dt}\lambda_i(t) = \omega_i \cdot \frac{\partial}{\partial \lambda_i} B_i(\lambda(t)) , i \in M . \quad (4.34) \)

From Theorem 9 of Rosen [161] we obtain the following result.

**Theorem 4.5** Under Assumptions 3 and 4 the dynamic algorithm (4.34) converges globally to the unique solution to the equilibrium conditions (4.32), (4.33), which characterize the vector $\lambda^*$ of class optimal arrival rates.

### 4.3.1.3 Algorithm with Time-Varying Toll: Social Optimality

Consider the dynamical system governed by the differential equation (4.29), and suppose now that each entering customer of class $i$ is charged a time-varying toll

\( \delta_i(t) = \sum_{k \in M} \frac{\partial}{\partial \lambda_i} G_k(\lambda(t)) , \quad (4.35) \)

$i \in M$. The system of differential equations is now

\( \frac{d}{dt}\lambda_i(t) = \omega_i \left[ U'_i(\lambda_i(t)) - [G_i(\lambda(t)) + \sum_{k \in M} \frac{\partial}{\partial \lambda_i} G_k(\lambda(t))] \right] , i \in M . \quad (4.36) \)

In this version of the dynamic algorithm the toll $\delta_i(t)$ (given by (4.35)) equals the overall external effect of class-$i$ flow: the marginal increase in the total waiting cost of all existing flows in all classes as a result of a marginal increase in $\lambda_i$.

The stability analysis of the algorithm in this case parallels that for social optimality in the single-class model (cf. Section 3.4.1 of Chapter 3), with the important difference that there may now be multiple points to which the algorithm can converge. Recall the objective function for social optimality in the multiclass model:

\( \mathcal{U}(\lambda) = \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda) .\)
