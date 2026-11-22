
$y_{ij}^{tn} = 0; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.5)$
\(\sum_{i \in N} y_{ij}^{tn} \le \sum_{i \in N} y_{ji}^{vn}; \quad \forall v \in V, e \in \mathcal{E} \quad (A.6)\)
\(\sum_{j \in N} y_{ji}^{tn} = \sum_{j \in N} y_{ij}^{vn} = A_i^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.7)\)
\(\sum_{i \in N} \sum_{j \in N} y_{ij}^{vn} \le M \left( \sum_{i \in N} \sum_{j \in N} y_{ij}^{vn-1} \right); \quad \forall v \in V, e \in \mathcal{E} \setminus 0 \quad (A.8)\)
\(\sum_{i \in N} x_i^{vn} \le M \left( \sum_{i \in N} x_i^{vn-1} \right); \quad \forall v \in V, e \in \mathcal{E} \setminus 0 \quad (A.9)\)
\(x_i^{vn} \le M A_i^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.10)\)
\(x_0^{vn} = 0; \quad \forall v \in V, e \in \mathcal{E} \quad (A.11)\)
\(\sum_{i \in N: i \neq j} x_i^{vn} \le d_j; \quad \forall i \in N \quad (A.12)\)
\(x_i^{vn} \le x_j^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.13)\)
\(\sum_{i \in N} x_i^{vn} \le Q; \quad \forall v \in V, e \in \mathcal{E} \quad (A.14)\)
\(q_j^{vn} \le Q + M(1 - y_{ij}^{vn}); \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.15)\)
\(q_j^{vn} \ge Q - M(1 - y_{ij}^{vn}); \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.16)\)
\(q_j^{vn} \le (q_i^{vn} - x_i^{vn}) + M(1 - y_{ij}^{vn}); \quad \forall i, j \in N, v \in V, e \in \mathcal{E} \quad (A.17)\)
\(q_j^{vn} \ge (q_i^{vn} - x_i^{vn}) - M(1 - y_{ij}^{vn}); \quad \forall i, j \in N, v \in V, e \in \mathcal{E} \quad (A.18)\)
\(q_i^{vn} \le M A_i^{vn}; \quad \forall i \in N, v \in V, e \in \mathcal{E} \quad (A.19)\)
\(t_e^0 = 0; \quad \forall v \in V \quad (A.20)\)
\(t_e^{vn+1} = t_e^{vn} + \sum_{i \in N} \sum_{j \in N} \tau_{ij} y_{ij}^{vn}; \quad \forall v \in V, e \in \mathcal{E} \setminus 0 \quad (A.21)\)
\(t_j^{vn} \ge t_i^{vn} + t_{ij} - M(1 - y_{ij}^{vn}); \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.22)\)
\(t_j^{vn} \ge t_i^{vn} + \tau_{ij} - M(1 - y_{ij}^{vn}); \quad \forall i, j \in N \setminus 0, v \in V, e \in \mathcal{E} \quad (A.23)\)
\(t_j^{vn} \le M A_j^{vn}; \quad \forall j \in N, v \in V, e \in \mathcal{E} \quad (A.24)\)
\(t_e^{vn-1} + \sum_{i \in N} \sum_{j \in N} \tau_{ij} y_{ij}^{vn-1} \le L; \quad \forall v \in V \quad (A.25)\)
\(0 \le x_k^{tn}, x_k^{vn} \le Q, 0 \le t_k^{vn}, t_k^{vn} \le L, \quad y_{ij}^{tn}, y_{ij}^{vn} \in \{0, 1\}; \quad \forall i, j \in N, v \in V, e \in \mathcal{E}\)

In this mathematical formulation, the objective function (A.2) maximizes the total amount of served demands. Constraints (A.3)–(A.5) ensure that each customer cannot be visited more than once on each trip. Constraint (A.6) implies that if a vehicle visits no customer during a trip, no traverse across nodes should be planned for that vehicle on that trip. On the other hand, constraint (A.7) states that if a customer is decided to be served, a route to visit that customer should be planned. Constraints (A.8) and (A.9) guarantee that trips of a vehicle should be planned consecutively. Constraints (A.10)–(A.14) restrict the

| \(\Psi_{v_n}\) | \(Q\) | RA-QN-CO | QN-CO | %QN-CO |
|---|---|---|---|---|
| Moderate | 25 | 164.3 | 161.3 | 1.9% |
| | 50 | 202.7 | 196.9 | 3.0% |
| | 75 | 217.1 | 211.9 | 2.5% |
| High | 25 | 358.3 | 358.2 | 0.0% |
| | 50 | 461.0 | 455.4 | 1.2% |
| | 75 | 515.5 | 501.5 | 2.8% |
| Very High | 25 | 551.7 | 551.7 | 0.0% |
| | 50 | 708.7 | 701.4 | 1.0% |
| | 75 | 790.3 | 776.7 | 1.8% |
| | | Avg | | 1.5% |

| \(\Psi_{v_n}\) | 25 | 50 | 75 | Avg |
|---|---|---|---|---|
| Moderate | 1.9% | 3.0% | 2.5% | 2.4% |
| High | 0.0% | 1.2% | 1.8% | 1.0% |
| Very High | 0.0% | 1.0% | 1.8% | 0.9% |
| Avg | 0.6% | 1.7% | 2.0% | 1.5% |

amount a vehicle can serve when visiting a customer on a trip by customer’s demand and vehicle capacity. Constraints (A.15)–(A.19) are flow balance constraints. Lastly, constraints (A.20)–(A.25) keep track of operation time and restrict it by the given duration limit.

## Appendix B. Extended computational results

This section provides extended results of the first and third experiment reported in Tables B.13–B.16. Note that row Avg reports averages over instances solved to optimality by APP.

## Appendix C. On-line-off-line QN-CO

In the previous experiments, we investigated the performance of the trained Q-network as a policy. More specifically, for a given Q-network that provides Q values for observation-action pairs, the policy applied the action with the maximum Q value. This section investigates the use of the trained Q-network as a reward-to-go approximation function in an on-line RA. The approach presented in this section is similar to the solution approach proposed in Emberson et al. (2017) where an off-line rollout value function is embedded into an RA in order to approximate the reward-to-go. In Appendix C.1, the proposed RA is explained in detail. We use instances and trained policies as illustrated in Section 5.1.1. Finally, we compare the performance of the proposed on-line-off-line QN-CO with the purely off-line method in Appendix C.2.

### C.1. Proposed rollout algorithm

The Rollout Algorithm is an on-line method in the form of forward dynamic programming that can be viewed as a one-step policy iteration (Bertsekas, 2013). Powell (2011) showed that if we roll out a known heuristic policy (the so-called base policy) to approximate the policy in go states, the resulting policy will be improved over the base policy. In on-line rollout algorithms, at each decision epoch the system goes to base of an available action at the current decision epoch by simulating the base policy after choosing that action. Interested readers may refer to a survey by Bertsekas (2013) for a detailed discussion about RAs.

Similar to what defined in Eq. (19), we let \(V^*(s_k)\) be the expected reward that can be obtained by starting from the state \(s_k\) and following the base policy \(\pi\). Accordingly, we define the rollout policy \(\Pi\) as:

\(\Pi(s_k) = \arg \max_{x_k \in \mathcal{X}(s_k)} [R(s_k, x_k) + \mathbb{E}_{\omega \in \Omega} [V^\pi(s_{k+1})] .\) (C.1)

### Table D.19 Table of notation.

| Category | Notation | Description |
| :--- | :--- | :--- |
| Problem identifiers | v | set of vehicles |
| | c_t | set of customers |
| | t_ij | travel time between locations i and j |
| | m | number of vehicles = |V| |
| | m, u_bar, b_bar | minimum, maximum, and average number of customers |
| | Q | capacity of the vehicle |
| | L | duration limit of the vehicle |
| | U | stochastic variability |
| MDP formulation | l^c_t, d^c_t, h^c_t | location, expected demand, and availability of customer c |
| | l^c_t, k | location of customer c at the remaining capacity of vehicle v |
| | k_t | decision epoch and the time at decision epoch k |
| | s_t, o_t | state and observation at decision epoch k |
| | F_t, H_t, G_t | state of target customers, waiting aggregations, and state of vehicles |
| | X^c_{t,k} | the active vehicle and the set of waiting customers at decision epoch k |
| | u^c_{t,k} | the active vehicle and the set of active vehicles at decision epoch k |
| | h^c_t | demand served by vehicle v at decision epoch k |
| | X^+_t | set of actions except for vehicle v |
| | X^c_t(v) | set of feasible actions to vehicle v |
| | C^c_t | set of customers being served |
| | w_t, w^c_t | realized demands and realized demand for customer c |
| | p \in P, C_t | heatmap partitions and the set of customer in that partition |
| | C_t | set of target customers to bound \hat{v} |
| | \hat{v} | set of target customers for bound \hat{v} |
| | p_c | equals to \frac{m \cdot d_c}{\sum_{c' \in C} d_{c'}} for customer c and vehicle c |
| Q-learning | \delta, \beta, \rho, c, \alpha | hyper parameters for Huber loss, target replacement, train probability, epsilon greedy, learning rate |
| | \theta, \theta' | primary and target neural networks to predict Q values |
| | 4.0 \Phi | temporal difference and loss function to train neural networks |
| | B, B | list and sample list of experiences |
| Instance generation | Z, Z | a zone and set of zones to generate instances |
| | I, I | an instance and the set of instances |
| | w_c, w^c, w^c | distributions for the number of customers in each zone, their coordinates, their expected demand, and their actual demand |
| | L | set of duration limits |
| | U | set of stochastic variabilities |
| | Q | set of vehicle capacities |

In our case, the base policy is provided by the Q values trained by the QN-CO method in the previous experiment. Therefore, we substitute the approximate value function \(V^k(s_{t+k-1})\) according to Eq. (C.1). Also, by following the MDP-CO formulation, we replace \(s_{t+k-1}A(s_{t+k-1})\) with \(R(s_{t+k-1})\) with \(A(s_{t+k-1})\). We rewrite the rollout policy \(\Pi\) as:

```
\(\Pi(s_{t+k}) = \arg \max_{x_k \in A(s_{t+k})} [R(s_{t+k}, x_k) + E_{w \sim W} [\max_{x' \in A(s_{t+k+1}, p')} Q(s_{t+k+1}, x')]]\) .
```

where \(p'\) represents the active vehicle in decision epoch \(k+1\). Note that, since the set of customers is realized at the beginning of the operation, the customer demands are the only source of uncertainty in the equation above. Therefore, the expectation function \(E[.]\) is computed over a finite set of sample scenarios for the realization of the stochastic demands (\(W\)). It is important to note that, according to Eq. (17), which defines the reward function for QN-CO, the actual reward is realized with a delay. However, it is not feasible to wait to receive the actual reward through on-line methods, such as RA. Therefore, instead of using the reward function as in Eq. (17), we define it as follows:

```
\(R(s_{t+k}, x_k) = \begin{cases} \bar{d}_c & x_k \text{ is a } c \in C_0 \\ 0 & \text{otherwise,} \end{cases}\)
```

where \(\bar{d}_c\) is the unserved demand of customer \(c\), if its actual demand is already realized; otherwise, it is the expected demand. It is important to note that Eq. (C.3), which is defined based on expected demands, is only used to evaluate state-action pairs in the RA. The performance of the proposed method in computational results is measured using realized demands.

The RA proceeds at decision epoch \(k\) by simulating the system for each possible action \(x_k \in A(s_{t+k})\) for one step and observe the immediate reward \(R(s_{t+k}, x_k)\) as well as the next observation \(o_{s_{t+k+1}}\). In the next observation, the maximum Q value of available actions is considered as the approximate reward expected to be obtained onward, denoted as \(\bar{J}\). The expected reward-to-go of each action is computed for a set of demand realizations (\(W\)). The action with the maximum \(\bar{J}\) will be selected as the best action to take (\(x^*\)) at decision epoch \(k\).

Given the delayed reward mechanism, we decided to simulate the problem for two steps for each action (instead of the traditional one-step) in our implementation. Therefore, the implemented Eq. (C.2) has been modified as:

```
\(\Pi(s_{t+k}) = \arg \max_{x_k \in A(s_{t+k})} E_{w \sim W} [R(s_{t+k}, x_k) + \gamma R(s_{t+k+1}, x^*_{k+1}) + \gamma^2 \max_{x^*_{k+2} \in A(s_{t+k+2}, p'')} Q(s_{t+k+2}, x^*_{k+2})]\) .
```

where \(x^*_{k+1}\) is the action in decision epoch \(k+1\) obtained according to the base policy \(\bar{\pi}\) (i.e., \(x^*_{k+1} = \arg \max_{x \in A(s_{t+k+1}, p')} Q(s_{t+k+1}, x')\)) and \(p''\) is the active vehicle in decision epoch \(k+2\). Algorithm 4 illustrates our proposed RA for each decision epoch \(k\), when the active vehicle is \(\bar{v}\), the global state is \(s_t\), and \(W\) is a finite set of demand realizations.

### C.2. Results for on-line-off-line QN-CO

In Section 5.1, we tested each trained policy for 250,000 realizations. However, because the rollout algorithm requires substantial on-line computing, testing across the same realization set would be computationally expensive. Therefore, we test the proposed on-line-off-line QN-CO for each instance \(i \in I\), with \(I = D \times Q\), on \(I(i)\) with 2,500 realizations (50 customer realizations \(\times\) 50 demand realizations). Furthermore, we only focus on harder instances with \(D =\)
