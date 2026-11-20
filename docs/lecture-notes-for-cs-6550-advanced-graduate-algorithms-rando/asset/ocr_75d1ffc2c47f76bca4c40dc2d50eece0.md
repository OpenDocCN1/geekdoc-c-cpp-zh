In summary, for SAT input f
Consider the ILP:

Max $\sum_{j=1}^m Z_j$
s.t. $\forall 1 \le i \le n, 0 \le Y_i \le 1$
$\forall 1 \le j \le m, 0 \le z_j \le 1$
and $\sum_{i \in c_j^+} Y_i + \sum_{i \in c_j^-} (1 - Y_i) \ge Z_j$
& $Y_i$'s & $z_j$'s are integers.

This ILP is equivalent to Max-SAT.

& hence we've shown Max-SAT $\rightarrow$ ILP?