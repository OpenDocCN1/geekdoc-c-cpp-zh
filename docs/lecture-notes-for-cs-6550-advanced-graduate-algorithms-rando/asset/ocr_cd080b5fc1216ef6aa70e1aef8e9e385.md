$Z(C_i \cup C_j) = \sum_{S \in M_{C_i \cup C_j}} y_S = \sum_{S \in M_{C_i}} y_S + \sum_{S \in M_{C_j}} y_S + y_{C_i \cup C_j}$
Since, $C_i \cup C_j$ is just added to $M_{C_i \cup C_j}$, $y_{C_i \cup C_j} = 0$

Hence,
$Z_{C_i \cup C_j} = Z(C_i) + Z(C_j)$
\(\Rightarrow\) (opt)$^{new}(C_i \cup C_j) \le 2(Z(C_i \cup C_j) - t)$ ,
end of proof of Lemma 4.

# Theorem : $\sum_{e \in E(F)} w_e \le 2(1 - \frac{1}{|F|}) \text{OPT-Steiner-tree}_{GST}$

Proof : At the end of the algorithm ($t = t_{end}$)
let the (important in $\Psi$ be $C^*$.
Then, at $t = t_{end}$ ,
$(\text{opt})(C^*) = \sum_{e \in F_{C^*}} w_e = \sum_{e \in E(F)} w_e$ .
$Z(C^*) = \sum_{S \in M_{C^*}} y_S = \sum_{S: S \text{ subset } T} y_S$ .