| transition | weight | priority/semantics |
|---|---|---|
| $t_4^{(q)}$ | 1 | 1 |
| $t_5^{(q)}$ | 1 | 1 |
| $t_6^{(q)}$ | 1 | 1 |
| $T_a^{(q)}$ | $\lambda$ | irrelevant |
| $T_s^{(q)}$ | $\mu$ | irrelevant |
| $T_\omega^{(q)}$ | $\omega$ | infinite-server |

TABLE 3.1. Characteristics of the transitions in the first GSPN model of a multiserver random polling system (p, q = 0, 1, 2, 3)

leaves queue q is modelled by a token in place $p^{(q)}$; the choice for the next queue is modelled by the free-choice conflict comprising the four immediate transitions $t_{r_0+t_1}^{(q)}, t_{r_2}^{(q)},$ and $t_{r_3}^{(q)}$. The firing of transition $t_i^{(q)}$ corresponds to the selection of the queue with index p as the next queue to be visited. Since the next queue to be visited must be selected according to a uniform distribution encompassing all queues, the four immediate transitions have identical weights. After the next queue has been selected, the server walks to the chosen queue. The timed transitions $T_{up}^{(q)}, p = 0, 1, 2, 3$ model the walk times to reach queue p from queue q; since they have infinite-server semantics, in a marking M they are assigned a rate equal to $M(p_{up}^{(q)})\omega$, where $\omega^{-1}$ is the mean walk time required to move from one queue to the next, and M(p) is the number of tokens in place p.

The characteristics of timed and immediate transitions in the GSPN model in Fig. 3.6 are summarized in Table 3.1. The last column gives the priority in case of immediate transitions and the service semantics in case of timed transitions; this specification is irrelevant for transitions $T_a^{(q)}$ and $T_s^{(q)}$, since their enabling degree is at most one.

The symmetries in the GSPN model in Fig. 3.6 can be exploited for the model reduction. This reduction can often be obtained by applying the reduction rules that were presented above; other times the intervention of the modeler is required.

As a first step, it is possible to apply rule $RR_{11}$ to the GSPN model in Fig. 3.6, to fold the subnets describing the choice of the next queue and the movement towards that queue. By doing so, we obtain the GSPN model in Fig. 3.7, where place $p_*$ is the folded equivalent of