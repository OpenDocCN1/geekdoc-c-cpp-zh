
**Assumption 4** There exists a compact polyhedral convex set, $\bar{A} \subseteq A := \prod_{i \in M} A_i$, such that

- 1. $G_i(\lambda) < \infty$ for all $i \in M$ and $\lambda \in \bar{A}$;
- 2. For each $\lambda \in A$, there exists a $\lambda' = (\lambda'_k, k \in M) \in \bar{A}$ for which the only active constraints among those defining $\bar{A}$ are (possibly) some of the nonnegativity constraints, and for which $B_i(\lambda') \ge B_i(\lambda)$ for all $i \in M$.

The effect of the strengthened requirement in Assumption 4 (2) is to ensure, not only that there exists an equilibrium solution $\lambda^*$ to the class-optimization problem that lies in the compact convex set $\bar{A}$, but also the restriction to normalized equilibrium points referred to above is not necessary. Assumption 4 is satisfied, for example, in queueing models with a single server working at rate $\mu$ in which $G_i(\lambda) \uparrow \infty$ as $\lambda \uparrow \mu$. Since the (stability) constraint, $\sum_{k \in M} \lambda_k = \lambda < \mu$, will never be binding at equilibrium, the $m$ multipliers that ensure complementary slackness at this constraint for each of the $m$ players must all equal zero at optimality. This removes the coupling concern and any dependence of the equilibrium on the normalizing weights.

Following Rosen [161], we define a weighted sum of the payoff functions, $\sum_{i \in M} \omega_i B_i(\lambda)$, for each vector $\omega$ of nonnegative weights, $\omega_i \ge 0, i \in M$. We then define the _pseudogradient_, $\mathbf{g}(\lambda, \omega)$, to have components $g_i(\lambda, \omega) = \omega_i \frac{\partial}{\partial \lambda_i} B_i(\lambda), i \in M$. Therefore, the Jacobian of the pseudogradient, $\mathbf{g}'(\lambda, \omega)$, has $ij$-th component

$$
g'_{ij}(\lambda, \omega) = \begin{cases} -\omega_i \psi_i & , i \neq j \\ -\omega_i(\psi_i + \eta_i) & , i = j \end{cases}
$$

where

$$
\psi_i := \frac{\partial}{\partial \lambda_i} G_i(\lambda) + \lambda_i \frac{\partial^2}{\partial \lambda_i^2} G_i(\lambda) > 0,
$$

and

$$
\eta_i := \frac{\partial}{\partial \lambda_i} G_i(\lambda) - U''_i(\lambda_i) > 0.
$$

In order to establish uniqueness of the equilibrium it suffices via Theorems 2 and 6 of Rosen [161] to show that $\mathbf{g}'(\lambda, \omega) + (\mathbf{g}'(\lambda, \omega))^T$ is negative definite for some $\omega > 0$. It therefore suffices to show that $\mathbf{g}'(\lambda, \omega)$ is negative definite for some $\omega > 0$. Letting $\omega_i = \psi_i^{-1}$ gives

$$
-g'(\lambda, \omega) = \begin{pmatrix} \frac{\psi_1 + \eta_1}{\psi_1} & 1 & \dots & 1 \\ 1 & \frac{\psi_2 + \eta_2}{\psi_2} & \dots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 1 & \dots & \frac{\psi_m + \eta_m}{\psi_m} \end{pmatrix},
$$

which is clearly symmetric and positive definite. Therefore $\mathbf{g}'(\lambda, \omega)$ is negative definite.

These arguments provide the following general existence and uniqueness result.

## 4.2.2.3 Proof of Theorem 4.1

As promised in the Section 4.2.1.1, we can also use this result to establish the existence and uniqueness of the individually optimal solution under Assumption 1, by constructing an equivalent class optimization problem.

Suppose Assumption 1 holds. For \(\lambda = (\lambda_i, i \in M)\) and \(i \in M\), define

\[
\hat{H}_i(\lambda) := \int_0^{\lambda_i} G_i(\lambda_1, ..., \nu_i, ..., \lambda_m) d\nu_i ,
\]
\[
\hat{B}_i(\lambda) := U_i(\lambda_i) - (\hat{H}_i(\lambda) + \lambda_i \delta_i) .
\]

Thus, \(\hat{B}_i(\lambda)\) can be interpreted as the net benefit per unit time to class \(i\) when the class-\(i\) waiting cost per unit time is \(\hat{H}_i(\lambda)\) rather than \(H_i(\lambda) = \lambda_i G_i(\lambda)\). Since \(G_i(\lambda)\) is increasing in \(\lambda_i\), it follows that \(\hat{H}_i(\lambda)\) is convex in \(\lambda_i\), for each set of fixed values \(\lambda_j, j \neq i\). Therefore, Assumption 3 holds with \(H_i\) replaced by \(\hat{H}_i\). It follows that \(\hat{B}_i(\lambda)\) is concave in \(\lambda_i\) for each set of fixed values of \(\lambda_j, j \neq i\). But Assumption 1 (2) implies that

\[
\frac{\partial}{\partial \lambda_i} \hat{B}_i(\lambda) = U'_i(\lambda_i) - (G_i(\lambda) + \delta_i) < 0 ,
\]

for all \(\lambda \in A - \tilde{A}\). This in turn implies that Assumption 4 (2) holds with \(B_i\) replaced by \(\hat{B}_i\). Since Assumption 1 (1) coincides with Assumption 4 (1), it follows from Theorem 4.2 that there exists a unique solution to the equilibrium conditions for the class-optimal problem with \(H_i\) replaced by \(\hat{H}_i\). But the equilibrium conditions for this class-optimal problem coincide with the equilibrium conditions for the individually optimal problem. Therefore, there exists a unique solution to the equilibrium conditions for the individually optimal problem. This completes the proof of Theorem 4.1.

## 4.2.2.4 Comparison of Class Optimal and Individually Optimal Solutions

From observing the optimality conditions for individual and class optimization, it follows that an individually optimal solution will also be optimal for the class-optimization problem with tolls \(\delta_i, i \in M\), if the toll charged to entering class-\(i\) customers in the individual-optimization problem equals

\[
\delta_i^c := \lambda_i^C \frac{\partial}{\partial \lambda_i} G_i(\lambda^C) + \delta_i .
\]

The additional toll for class \( i \) is just the external effect imposed on other class-\(i\) customers – the marginal increase in the total waiting cost incurred by all existing flows of class \( i \) – of a marginal increase in the flow of class \( i \) (evaluated at the class-optimal flow allocation, \(\lambda^C\)). In this way the individually optimizing customers are forced to take account of the effect of their decision on other members of their own class (but not, of course, on members of other classes). Since \( G_i(\lambda) \) is increasing in \( \lambda_i \), the external effect is nonnegative (positive if \( \lambda_i^* > 0 \)) and hence \( \delta_i^c \ge \delta_i > 0 \), if \( \lambda_i^* > 0 \).

## 4.2.3 Socially Optimal Arrival Rates

Consider a flow allocation, \( \lambda = (\lambda_i, i \in M) \). The net benefit per unit time for class \( i \) is

\( B_i(\lambda) = U_i(\lambda_i) - \lambda_i G_i(\lambda) . \quad (4.22) \)

A socially optimal allocation of arrival rates \( \lambda^* = (\lambda_i^*, i \in M) \) to the classes is defined as one that maximizes the aggregate net benefit to all classes. It may thus be found by solving the following optimization problem:

\( (\mathbf{P}) \quad \max_{(\lambda_i \ge 0, i \in M)} \mathcal{U}(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda) \quad \text{s.t.} \quad \lambda_i \ge 0, \quad i \in M . \)

(Since tolls are simply transfer fees, they do not appear in the objective function for social optimality.)

A socially optimal allocation of arrival rates \( \lambda^* = (\lambda_i^*, i \in M) \) must satisfy the following **KKT** conditions, which are necessary for an optimal solution to Problem **(P)**: for all \( i \in M \),

\( U'_i(\lambda_i) \le G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda) ; \quad (4.23) \)
\( U'_i(\lambda_i) = G_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} G_k(\lambda) , \text{if } \lambda_i > 0 . \quad (4.24) \)

### 4.2.3.1 Comparison of Socially Optimal and Toll-Free Individually Optimal Solutions

Comparing these equations to the equilibrium conditions for an individually optimal solution, we see that the individually optimal arrival rates will also be socially optimal if incoming customers of class \( i \) are charged a toll

\( \delta_i^* := \sum_{k \in M} \lambda_k^* \frac{\partial}{\partial \lambda_i} G_k(\lambda^*) . \)

As expected, the socially optimal toll for class \( i \) is just the *external effect* – the marginal increase in the total waiting cost incurred by all existing flows – of a marginal increase in the flow of class \( i \) (evaluated at the socially optimal flow allocation, \( \lambda^* \)). By charging this socially optimal toll at each resource, the facility operator can induce individually optimizing classes to behave in a socially optimal way, thereby making the Nash-equilibrium flow allocation for individual optimality coincide with a socially optimal solution.

**Remark 1** For this general model in which the waiting-cost functions, \( G_k(\lambda) \), and their partial derivatives may depend on the entire vector, \( \lambda = \)
