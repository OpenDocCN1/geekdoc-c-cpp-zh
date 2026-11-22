

| Avg Imp. | L | | | Q | | | U | | | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| | S | M | L | 25 | 50 | 75 | L | M | H | |
| %NQLQ | 9.2% | 3.2% | 1.4% | 6.3% | 4.0% | 3.3% | 4.5% | 4.9% | 4.3% | 4.6% |
| %GHQ | -3.1% | -1.4% | -0.3% | -1.3% | -1.5% | -1.9% | -2.5% | -1.7% | -0.5% | -1.6% |

| Avg Imp. | L | | | U | | | Total |
|---|---|---|---|---|---|---|---|
| | S | M | L | L | M | H | |
| %QN-CO | -4.6% | -2.2% | -0.1% | -2.3% | -2.5% | -2.0% | -2.3% |
| %GLQ | 2.9% | 1.6% | 0.3% | 1.5% | 1.4% | 1.9% | 1.6% |
| %GHQ | -6.8% | -4.4% | 0.2% | -4.3% | -3.9% | -2.8% | -3.7% |

| Avg Imp. | L | | | U | | | Total |
|---|---|---|---|---|---|---|---|
| | S | M | L | L | M | H | |
| %QN-CO | -2.2% | 0.0% | 0.0% | -1.2% | -0.9% | -0.3% | -0.7% |
| %GLQ | 5.4% | 9.9% | 0.4% | 2.7% | 3.3% | 3.8% | 3.2% |
| %GHQ | -4.5% | -2.3% | 0.3% | -2.2% | -2.2% | -1.1% | -2.2% |

| Avg Imp. | L | | | U | | | Total |
|---|---|---|---|---|---|---|---|
| | S | M | L | L | M | H | |
| %QN-CO | -4.3% | -1.9% | -0.2% | -2.7% | -2.2% | -1.4% | -2.1% |
| %GLQ | 3.2% | 1.9% | 0.2% | 1.0% | 1.8% | 2.5% | 1.8% |
| %GHQ | -6.6% | -4.2% | 0.1% | -4.7% | -3.6% | -2.3% | -3.5% |

| V_z | Values | Probabilities | n_z | \bar{n} |
|---|---|---|---|---|
| Very Low | {0, 1, 2} | {0.5, 0.3, 0.15} | 0.6 | 10 |
| Low | {0, 1, 2} | {0.3, 0.3, 0.3} | 1.0 | 15 |
| Moderate | {0, 1, 2, 3} | {0.1, 0.4, 0.4, 0.1} | 1.5 | 23 |
| High | {2, 3, 4, 5} | {0.1, 0.4, 0.4, 0.1} | 3.5 | 53 |
| Very High | {4, 5, 6, 7} | {0.1, 0.4, 0.4, 0.1} | 5.5 | 83 |

route for each instance \( i \in I \). The computing times for establishing initial routes are not reported in Goodson et al. (2016). However, results shared with us by the authors, we conclude that the average CPU time dedicated to obtaining high-quality initial solutions for instances with 75 customers was 25,466 s (\(\approx\) 7 hours). Therefore, GHQ may not be suitable for situations where customers are variable and there is a relatively short time horizon (less than 7 h). Between the realization of the customers and the start of the day, there is not enough computation time to train for 24 to 36 h, can be used with no further retraining as long as the instance (including the associated distribution functions and parameters such as L, Q, U) remains the same. Therefore, we can roughly claim that using our method for more than five (\(\approx \frac{26}{7}\)) operating days is computationally advantageous over the GHQ. Summarizing, we observed that QN-CO and GLQ are analogous in the sense they both start with a random initial policy and solution. Results showed that the QN-CO method could outperform GLQ by 4.6% on average. On the other hand, the average gap between QN-CO and GHQ, where a high-quality initial solution is required, is -1.6%. However, results showed that the advantages of starting from a high-quality initial solution become less pronounced for higher values of stochastic variability. Furthermore, obtaining high-quality initial solutions is computationally expensive, and QN-CO resulted computationally advantageous with respect to GHQ after five days of operations.

### 5.3. Generalized QN-CO

The previous section showed that when QN-CO is trained on VRPSD instances, it can compete with Goodson et al. (2016). However, it was necessary to train a new policy for each instance \( i \in I \). In this experiment, we further explore the flexibility of the QN-CO in terms of its generalization capabilities. Specifically, we investigate whether it is possible to train one QN-CO model to solve a group of VRPSD instances \( I' \), where \( I' \subset I \). This also has some practical advantages, as it would be beneficial for a manager to apply the same policy regardless of, for example, the duration limit. We use the same instances described in Section 5.2.1, but we restrict our analysis to instances with Q = 50 (i.e., \( I = L \times \{50\} \times U \)). We carry out the experiment in three steps. In the first step, we aggregate instances with respect to the duration limit L. Accordingly, we train three policies, each for a \( U \in U \). More specifically, in instances aggregated over L, the duration limit follows a uniform distribution function to pick a value from L. Similarly, we generalize the method over the stochastic variability U in the next step. In the last step, we generalize over the duration limit U. In this setting, a single policy is trained to solve all nine instances. To obtain a fair comparison to QN-CO, we append the value of the component on which we are aggregating to the observation representation. For example, when aggregating over the duration limit, we pass L as an extra component into Eq. (26), resulting in \( o_{n,z} = [F_z(H_z|q_z)]_{z \in I} \).

| Notation | Description |
|---|---|
| N | set of nodes, N = C_u U {0}, Node 0 represents the depot. |
| i, j | index of nodes in N |
| E | set of trips for a vehicle, e \in E, E = {0, 1, ..., E - 1} |
| E | set of trips for a vehicle |
| M | a big bound for the number of trips for a vehicle |
| x^v_e | the amount of node i's demand that is served by vehicle v in trip e |
| y^v_e | binary variable takes 1 if node i is immediately visited after node j by vehicle v in trip e |
| z^v_e | binary variable takes 1 if customer i is visited by vehicle v in trip e |
| q^v_e | available capacity of vehicle e when it arrives at node i in trip e |
| t^v_e | time at which the vehicle v arrives at node i in trip e |
| tau^v_e | time at which the vehicle e leaves the depot for trip e |

in Appendix B. Table 8 reports the improvement percentage of the generalized policy over the benchmarks, averaged for each instance characteristic. Results show that the aggregation over the duration limit performs on average 2.3% and 3.7% worse than the individual policies (QN-CO) and the GHQ, however, it still outperforms the GLQ by 1.6%. It can also be seen that the gap between QN-CO_L and QN-CO decreases when the duration limit gets longer (i.e., from -4.6% to -0.1%). Also, the aggregation works relatively better in higher stochastic variability.

Table 9 reports the results of the second step (QN-CO_2), where instances are aggregated with respect to the stochastic variability. Detailed results are provided in Table B.15 in Appendix B. Similar to the previous analysis, we compare the results with the individual (QN-CO) and benchmark (GLQ and GHQ) policies. Results show that our method can handle a broader range of instances at the expense of performing on average 0.7% worse than the individual policies. Interestingly, it can be seen that the generalized QN-CO performs as well as the individual policies in instances with Medium and Long duration limits. Although the generalized model has a gap of -2.2% with the GHQ, it still considerably outperforms the GLQ (3.2%).

Finally, Table 10 reports the performance of the single policy trained on all nine instances (QN-CO_All). Detailed results are provided in Table B.16 in Appendix B. Similar to Tables 8 and 9, we compare the results with the individual (QN-CO) and benchmark (GLQ and GHQ) policies. Results show that QN-CO_All is able to solve a set of instances with varying values of L and U at the expense of a 2.1% reduction of the performance quality. Confronting these results with those obtained in Tables 8 and 9, we can deduce that most of the performance deterioration comes from the generalization over the time limit dimension L. This experiment also shows that, if suitably trained, the proposed algorithm can be adapted to handle problems with varying features such as, for example, different duration limits.

![](img/6b552148bee7dd4ab298cef20440a103_15_0.png)

### 5.4. Managerial insights

We proposed two models for the VRP-VCSD, i.e., MDP-C and MDP-CO. For MDP-C, we experimented with solution methods RP, GP, HP and QN-C, whereas for MDP-CO we experimented with QN-CO. From a modeling perspective, the MDP-CO is the more involved model out of the two, as it requires the definition and implementation of the observation function. However, this model allows using the QN-CO, which achieves the highest quality of results. If decision-makers are willing to trade solution quality with methodological simplifications, then we recommend using the MDP-C with HP. Notably, the HP method is able to achieve results comparable to QN-CO and QN-CO by 4.9%. More generally, the proposed QN-CO method outperforms all benchmarks at every level of density and vehicle capacity. However, it requires the training of the Q network, which entailed almost 36 h of computing time. In contrast, the HP does not require any training time, and thus might be appealing for preliminary testing of realistic applications. We believe that the gain in profit achieved by the QN-CO justifies this training time, since realistic VRP-VCSD applications would be solved daily.

## 6. Conclusions

Motivated by a distribution planning problem arising in domestic donor collection services, we introduced the VRP-VCSD. In this problem, customer locations and demands are stochastic, and a fleet of capacitated vehicles must complete the service within a specified time limit. The goal is to maximize the total served demand. We proposed a new MDP formulation for the problem, and we first follows traditional MDP formulation, while the second, denoted by MDP-C, imposes the consecutive action selection strategy, where a decision is made for a single vehicle only at each decision epoch. The MDP-C formulation enabled us to reduce the dimension of the action space, thus resulting in a more tractable formulation. In the third formulation, denoted by MDP-CO, we proposed an observation function that substitutes the variable-sized state vector with a smaller vector with a fix size, representing the observation of the vehicle for which a decision must be made. In particular, the proposed observation function is defined as a vector of stochastic customers via a heap-sorted arrangement of the visited customers. More specifically, this approach partitions the stochastic set of customers geographically, and encodes it as a fixed-size vector. We then solved the resulting problem by a Q-learning algorithm. For this purpose, we developed two-layer artificial neural network to approximate state-action Q functions. Computational results showed that our method significantly outperforms five benchmarks policies (APP, QN-C, RP, GP, and HP). Although APP provided better bounds than the other benchmarks, it could only handle instances with up to 15 customers. Comparing against QN-C, which implements a Q-learning algorithm on the MDP-C formulation, our method outperforms it when the problem size increases.

Our results demonstrate that, while the method outperforms HP by a considerable margin, the HP benchmark offers a simple method that provides fairly good performance. This may be appealing to practitioners who prioritize implementation simplicity over solution quality. It is worth noting that the strong performance of HP suggests that the adoption of target customers as state features in the observation function efficiently captures the pertinent state information. Furthermore, we evaluated the QN-CO on the VRPSD, which is a particular

