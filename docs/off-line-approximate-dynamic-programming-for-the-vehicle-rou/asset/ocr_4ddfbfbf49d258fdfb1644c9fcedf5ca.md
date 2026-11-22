# Table D.19 Table of notation.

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

# C.2. Results for on-line-off-line QN-CO

In Section 5.1, we tested each trained policy for 250,000 realizations. However, because the rollout algorithm requires substantial on-line computing, testing across the same realization set would be computationally expensive. Therefore, we test the proposed on-line-off-line QN-CO for each instance \(i \in I\), with \(I = D \times Q\), on \(I(i)\) with 2,500 realizations (50 customer realizations \(\times\) 50 demand realizations). Furthermore, we only focus on harder instances with \(D =\)