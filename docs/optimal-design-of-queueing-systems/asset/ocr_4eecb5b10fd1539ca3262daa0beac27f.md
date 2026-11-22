consider a network of FIFO M/M/1 facilities operating in steady state. Let \(\mu_j\) denote the service rate at facility \(j, j \in J\), and suppose a FIFO queue discipline is used at each facility. Then

\(W_j(\nu_j) = \frac{1}{\mu_j - \nu_j}, 0 \le \nu_j < \mu_j,\) (8.1)

with \(W_j(\nu_j) = \infty\) for \(\nu_j \ge \mu_j, j \in J\).

As we have noted previously, the formula (8.1) for \(W_j(\nu_j)\) also holds for a network of M/GI/1 facilities each of which operates under the processor-sharing (PS) or last-in, first-out, preemptive-resume (LIFO-PR) discipline.

As in our previous models for selection of arrival rates, the solution to the decision problem depends on who is making the decision and what criteria are being used. The decision may be made by the individual customers, each concerned only with its own net utility (individual optimality), by an agent for each class concerned with the net benefit received by that class (class optimality), by an agent interested in maximizing the aggregate net utility to all customers (social optimality), or by a system operator interested in maximizing profit (facility optimality).

Before considering several special cases of the general model, we first establish the existence (and in some cases uniqueness) of solutions for each of these optimality criteria in the setting of the general model, under weak conditions on the utility and waiting-cost functions. We also show that many of the results from the previous chapter concerning the Price of Anarchy extend with appropriate modifications to the general multiclass model.

# 8.1.1 Individually Optimal Arrival Rates

The equilibrium conditions for an individually optimal allocation are

\(U'_i(\lambda_i) \le \xi_i + \sum_{j \in \mathcal{E}_r} (G_{ij}(\nu_j) + \delta_j), i \in M, r \in R_i,\) (8.2)
\(U'_i(\lambda_i) = \xi_i + \sum_{j \in \mathcal{E}_r} (G_{ij}(\nu_j) + \delta_j), \text{if } \lambda_{ir} > 0, i \in M, r \in R_i,\) (8.3)
\(\nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, j \in J,\) (8.4)
\(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M,\) (8.5)
\(\lambda_{ir} \ge 0, i \in M, r \in R_i.\) (8.6)

# 8.1.1.1 Existence and Uniqueness of Individually Optimal Solution

Under a mild technical assumption, we can show that there exists a unique solution to the equilibrium conditions (8.2)-(8.6).