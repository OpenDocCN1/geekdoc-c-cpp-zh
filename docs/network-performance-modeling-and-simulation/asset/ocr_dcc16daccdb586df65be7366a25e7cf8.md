Using (22), (27) and (28) we obtain

```
\sum_{i \in P(t), i \neq j} H_i(t+x)^+ \le \sum_{i \in P(t), i \neq j} (H_i(t)^+ + x\theta_i) \le ((P(t)) - 1)x(1 - \theta_j) + \sum_{i \in P(t), i \neq j} x\theta_i, (29)
```

```
\sum_{i \notin P(t)} H_i(t+x)^+ \le \sum_{i \notin P(t)} x\theta_i, (30)
```

where |A| is the cardinality of the set A. By the assumption for this case,

```
H_j(t+x)^+ < x(1 - \theta_j). (31)
```

Combining, (29)-(31) we finally have

```
\sum_{i=1}^C H_i(t+x)^+ \le |P(t)|x(1 - \theta_j) + \sum_{i \notin P(t)} x\theta_i \le CU. (32)
```

Inequalities (26) and (32) conclude the proof of (21). The steps in the proof can be examined to conclude that the bound in (32) does not depend in any way on the stochastic nature of either the arrival processes or service times. To complete the proof of the theorem, we need to verify that

```
(W_1(FCFS, 0, t) - W_1(FPS, 0, t))^+ \le CU. (33)
```

Note that the switch is working slower in the FCFS system than in the FPS system. Therefore if the FCFS system works for one unit of time, then the work done will be counted as \(\theta_1\) units of work. Proving inequality (33) will complete the proof of the theorem, because (33) states that at any time t, for class 1 packets, the maximum amount by which the total work done during [0,t] in the FCFS system can exceed that done in the FPS system is CU.

Proof of (33): Using the definition of \(H_1(t)\), we have

```
H_1(t) = \theta_1(t - l_1(t)) - W_1(FPS, l_1(t), t) \ge W_1(FCFS, l_1(t), t) - W_1(FPS, l_1(t), t), (34)
```

because the FCFS system need not always be busy in \([l_1(t), t]\), and is slowed down by a factor of \(\theta_1\). Inequalities (21), (34) and the definition of \(l_1(t)\), imply that

```
(W_1(FCFS, H_1(t), t) - W_1(FPS, l_1(t), t))^+ \le CU (35)
```

```
N_1(FPS, l_1(t)) = 0 (36)
```