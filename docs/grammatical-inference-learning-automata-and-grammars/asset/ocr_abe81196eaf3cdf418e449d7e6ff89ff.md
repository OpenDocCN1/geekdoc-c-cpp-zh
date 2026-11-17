```
Algorithm 12.3: PROMOTE.
Input: a DFA : $\mathcal{A} = \langle \Sigma, Q, q_0, F_\text{A}, F_\text{R}, \delta \rangle$, a BLUE state $q_a$, sets RED, BLUE
Output: a DFA : $\mathcal{A} = \langle \Sigma, Q, q_0, F_\text{A}, F_\text{R}, \delta \rangle$, sets RED, BLUE updated
RED $\leftarrow$ RED $\cup \{q_a\}$;
for $a \in \Sigma : q_{ua}$ is not RED do add $q_{ua}$ to BLUE;
return $\mathcal{A}$
```

should become RED. We call this a *promotion* and describe the process in Algorithm 12.3. The notations that are used here apply to the case where the states involved in a promotion are the basis of a tree. Therefore, the successors of node $q_a$ are named $q_{ua}$ with $a$ in $\Sigma$.

# 12.3 Gold's algorithm

The first non-enumerative algorithm designed to build a DFA from informed data is due to E. Mark Gold, which is why we shall simply call this algorithm GOLD. The goal of the algorithm is to find the minimum DFA consistent with the sample. For that, there are two steps. The first is deductive: from the data, find a set of prefixes that have to lead to different states for the reasons given in Section 12.2.2 above, and therefore represent an incompressible set of states. The second step is inductive: alas, after finding the incompressible set of states, we are not done because it is not usually easy or even possible to 'fold in' the rest of the states. Since a direct construction of the DFA from there is usually impossible, (contradictory) decisions have to be taken. This is where artificial intelligence techniques might come in (see Chapter 14) as the problems one has to solve are proved to be intractable (in Chapter 6).

But as more and more strings become available to the learning algorithm (i.e. in the identification in the limit paradigm), the number of choices left will become more and more restricted, with, finally, just one choice. This is what allows convergence.

# 12.3.1 The key ideas

The main ideas of the algorithm are to represent the data (positive and negative strings) in a table, where each row corresponds to a string, some of which will correspond to the RED states and the others to the BLUE states. The goal is to create through promotion as many RED states as possible. For this to be of real use, the set of strings denoting the states will be *closed* by prefixes, i.e. if $q_{ua}$ is a state so $q_u$. Formally:

> **Definition 12.3.1 (Prefix- and suffix-closed sets)** A set of strings $S$ is *prefix-closed* (respectively *suffix-closed*) $\text{if}_{def} uv \in S \implies u \in S$ (respectively if $uv \in S \implies v \in S$).

No inference is made during this phase of representation of the data: the algorithm is purely deductive.