
\pi = \delta_j + G_j(\lambda_j), \text{ if } \lambda_j > 0, j \in J,
\sum_{j \in J} \lambda_j = \lambda,
\lambda_j \ge 0, j \in J.

Let us begin by considering the case n = 2. To keep the exposition simple, we shall assume that the arrival rates at both facilities are positive in an optimal solution. In this case we can write the problem as

\max_{\{\pi, \lambda_j, \delta_j=1,2\}} \lambda_1 \delta_1 + \lambda_2 \delta_2
\text{s.t.} \quad \pi = \delta_1 + G_1(\lambda_1),
\pi = \delta_2 + G_2(\lambda_2),
\lambda_1 + \lambda_2 = \lambda,
\lambda_1 \ge 0, \lambda_2 \ge 0.

Using the equality constraints to eliminate the variables $\pi$ and $\lambda_2$, we obtain the following equivalent formulation:

\max_{\{\lambda_1, \delta_j=1,2\}} \lambda_1(\delta_1 - \delta_2) + \lambda \delta_2
\text{s.t.} \quad \delta_1 - \delta_2 = G_2(\lambda - \lambda_1) - G_1(\lambda_1),
\lambda_1 \ge 0.

Substituting for $\delta_1 - \delta_2$ in the objective function leads to the following formulation with $\lambda_1$ and $\delta_2$ as the only decision variables:

\max_{\{\lambda_1, \delta_2\}} \lambda_1(G_2(\lambda - \lambda_1) - G_1(\lambda_1)) + \lambda \delta_2
\text{s.t.} \quad \lambda_1 \ge 0.

Differentiating the objective function with respect to $\lambda_1$ yields the first-order optimality condition,

G_2(\lambda - \lambda_1) - G_1(\lambda_1) + \lambda_1(-G'_2(\lambda - \lambda_1) - G'_1(\lambda_1)) = 0,

which must be satisfied by an interior maximum, $0 < \lambda_1 < \lambda$. (Note that there may be multiple solutions to this equation, since the objective function is not necessarily concave (or even unimodal) in $\lambda_1$.) For any given value of $\delta_2$, the corresponding value of the toll, $\delta_1$, to be charged at facility 1 is given by

\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1). \quad (6.40)

Note that this equation implies that $\delta_1 > \delta_2$, since $G_2(\lambda - \lambda_1) > G_1(\lambda_1)$ in an optimal solution to the given maximization problem.

Recall, however, that the problem is symmetric in facilities 1 and 2, so we could equally well have eliminated $\lambda_1$ to obtain an equivalent formulation with $\lambda_2$ and $\delta_1$ as the only decision variables:

\max_{\{\lambda_2, \delta_1\}} \lambda_2(G_1(\lambda - \lambda_2) - G_2(\lambda_2)) + \lambda \delta_1
\text{s.t.} \quad \lambda_2 \ge 0.

Differentiating this objective function with respect to $\lambda_2$ yields the first-order optimality condition,

G_1(\lambda - \lambda_2) - G_2(\lambda_2) + \lambda_2(-G'_1(\lambda - \lambda_2) - G'_2(\lambda_2)) = 0,

which must be satisfied by an interior maximum, $0 < \lambda_2 < \lambda$. For any given value of $\delta_1$, the corresponding value of the toll, $\delta_2$, to be charged at facility 2 is given by

\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2). \quad (6.41)

But, by symmetry, $G_1(\lambda - \lambda_2) > G_2(\lambda_2)$ in an optimal solution to the given maximization problem. Hence, $\delta_2 > \delta_1$, a contradiction of our previous conclusion that $\delta_1 > \delta_2$.

We must conclude that there is no set of values $\lambda_j, \delta_j, j=1,2$, that simultaneously satisfy the two first-order optimality conditions for $\lambda_1$ and $\lambda_2$. What has gone wrong here? Looking again at the objective function in the first reformulation of the problem, we see that there is also a term, $\lambda \delta_2$, which we had been neglecting. Since $\delta_2$ is a decision variable, in addition to $\lambda_1$, it follows that the objective function can be made arbitrarily large by selecting a suitably large value of $\delta_2$, whatever the value of $\lambda_1$. (Symmetrically, in the second reformulation, the objective function can be made arbitrarily large by selecting a suitably large value of $\delta_1$, whatever the value of $\lambda_2$.)

This tells us that the objective function in the cooperative facility optimization problem with fixed $\lambda$ is actually unbounded: the facility operator(s) can obtain an arbitrarily large profit by charging sufficiently large tolls.

Recall that we observed a similar phenomenon in the case of a single facility in which the arrival rate was fixed and the toll (in addition to the service rate) was variable. (See Section 5.3.3 of Chapter 5.) For any fixed value of the service rate, we observed there that the facility operator could earn an arbitrarily large profit by setting the toll at an arbitrarily large value.

### Remark 9

Another way to arrive at this conclusion is to imagine a dynamic, sequential toll-setting process along the lines of the dynamical-system models proposed in Chapter 3. Suppose that servers 1 and 2 adjust their tolls in turn, using the first-order optimality conditions given above. That is, for a given value of $\delta_2$, server 1 employs its “best reply” and charges the toll

\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1) > \delta_2.

Server 2 then adjusts its toll, also in accordance with its “best reply,” resulting in

\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2) > \delta_1.

This process continues ad infinitum, resulting in a sequence of strictly increasing tolls, approaching infinity. It is important to remember that the servers, although acting sequentially, are still cooperating. That is, each is setting its arrival rate and toll in accordance with the objective of maximizing the total value of all tolls collected.

We shall see (in Section 6.1.3.5) that this result – the fact that the facilities, by cooperating, can earn an arbitrarily large profit – does not hold if the facilities compete, that is, if each is concerned only with maximizing its own profit. Moreover, the result does not hold in general when the total arrival rate, $\lambda$, is not fixed but instead is determined by maximization of a concave utility function, $U(\lambda)$. A little reflection should convince the reader that, indeed, there is something special, perhaps even peculiar, about the assumption that the total arrival rate is fixed. This assumption requires that the demand be completely *inelastic*: no matter how large the tolls and/or the waiting costs, the total demand on the system remains fixed. With this perspective, it is not so surprising that the facilities, by cooperating, can “get away with” charging exorbitant tolls.

Now, with these insights in mind, let us turn our attention to the problem with more than two facilities ($n > 2$). Using the same analysis that led to the formulation of the problem with a variable total arrival rate as Problem (**P**), we can reformulate the problem with a fixed total arrival rate as one of solving the maximization problem,

\max_{(\pi, \lambda_j, j \in J)} \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j)
\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,
\quad \lambda_j \ge 0, \quad j \in J,

and then choosing $\delta_j$, to satisfy (6.38) and (6.39) for all $j \in J$. Now we see that, whatever the values of $\lambda_j, j \in J$, the objective function may be made arbitrarily large by choosing a sufficiently large value of $\pi$. Thus, the result obtained above for n = 2 generalizes to n > 2.

### Remark 10

In fact, the unboundedness of the facility optimization problem with a fixed total arrival rate was foreshadowed in Remark 1 in Section 6.1.1.1, where we considered the individual optimization problem. There we observed that adding the same constant to the toll at each facility has no effect on the individually optimal arrival rates at the facilities when the total arrival rate is fixed. It follows from this observation that, given *any* set of tolls, $\delta_j, j \in J$ (with associated individually optimal arrival rates, $\lambda_j, j \in J$, such that $\sum_{j \in J} \lambda_j = \lambda$), by adding a positive constant $K$ to each toll we can increase the revenue at facility $j$ by $\lambda_j K$ and the total revenue by $\lambda K$. Thus, there cannot be a finite optimal solution, $\delta_j, j \in J$, to the cooperative facility optimization problem with fixed total arrival rate $\lambda$.

Now suppose, for some reason, that we are not free to choose an arbitrarily large value for $\pi$. Suppose instead that we are given a fixed value of $\pi$ and then wish to find the values of $\lambda_j, j \in J$ (equivalently, the values of the tolls, $\delta_j, j \in J$) that will maximize the total revenue received by the cooperating servers. Then it follows from the above formulation (in which $\pi$ is now fixed,
