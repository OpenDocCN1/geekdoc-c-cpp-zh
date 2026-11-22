extends to any queuing system with this property. A sufficient condition for $pf'(\rho)/f(\rho)$ to be nondecreasing is that $f(\rho)$ be log convex.

We studied the special case of a system of parallel M/M/1 facilities in Section 1.5 of Chapter 1 and graphically displayed the individually optimal and socially optimal arrival rates for an example with three facilities. Figures 1.7, 1.9, and 1.10 illustrate the behavior predicted by Theorem 6.7.

Heavy Traffic Limits. By definition a socially optimal allocation has a lower total cost, $C^* := \sum_j \lambda_j^* W_j(\lambda_j^*)$, than that of an equilibrium allocation, $C' := \sum_{j \in J} \lambda_j' W_j(\lambda_j')$. How much lower? That is, what can we say about the ratio, $C_e/C_s^*$ facilities.

Theorem 6.8 Suppose each facility operates as an M/M/1 queue in steady state. Assume $\mu_j = 1, j \in J$. Let $\mu := \sum_{j \in J} \mu_j$. Then

$$\lim_{\lambda \uparrow \mu} C_e/C_s = n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2 \le n.$$

Proof (See Exercise 1 below.) $\blacksquare$

Note that $C_e/C_s$ attains its lower bound, 1, in the symmetric case: $\mu_j = \mu/n, j=1,...,n$. (Of course, in this case the individually optimal and socially optimal allocations coincide at all levels of traffic: $\lambda_j^* = \lambda_j^* = \lambda/n$). The upper bound, $n$, is the least upper bound, since it is the limit as $\epsilon \to 0$ of $n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2$ for the (very unsymmetric) case $\mu_1 = \mu - (n-1)\epsilon, \mu_j = \epsilon, j=2,...,n$.

Exercise 1 Prove Theorem 6.8. (Hint: As $\lambda \uparrow \mu$, all facilities will eventually be open in both the individually optimal and the socially optimal allocations.)

# 6.1.3 Facility Optimal Arrival Rates and Tolls

As in the case of a single-facility queueing system, one may also consider the system from the point of view of a facility operator whose goal is to set tolls that will maximize its revenue. Now, however, we have multiple facilities, each of which may have its own operator. Or there may be a single operator who manages (and sets prices for) all the facilities. Naturally the resulting arrival rates differ according to which of these scenarios prevails. We shall refer to the former scenario as competing facilities and the latter as cooperating facilities. We shall consider only the case of cooperating facilities.

# 6.1.3.1 Cooperating Facilities

Suppose a single operator (or a team of cooperating operators) sets the tolls, $\delta_j$, for all facilities $j \in J$. The goal is to maximize the total profit. We assume that the costs of operating the facilities are fixed. (Later (cf. Section 6.3.3)