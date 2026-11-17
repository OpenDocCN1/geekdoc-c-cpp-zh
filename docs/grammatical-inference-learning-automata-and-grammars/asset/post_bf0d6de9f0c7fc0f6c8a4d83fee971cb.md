
## Algorithm 14.5: EDSM $\mathcal{A}$.

```
Input: $S = (S_+, S_-)$, functions COMPATIBLE, CHOOSE
Output: $\mathcal{A} = (\Sigma, Q, q_0, F_{\mathcal{A}}, \mathbb{R}_{\mathcal{A}}, \delta)$
$\mathcal{A} \leftarrow \text{BUILD-PTA}(S_+); \text{RED} \leftarrow \{q_1\}; \text{BLUE} \leftarrow \{q_a : a \in \Sigma \text{ and } S_+ \cap a \Sigma^* \neq \emptyset\}$;
while $\text{BLUE} \neq \emptyset$ do
  promotion $\leftarrow$ false;
  for $q_b \in \text{BLUE}$ do
    if not promotion then
      $bs \leftarrow -\infty$;
      altsonemerge $\leftarrow$ false;
      for $q_r \in \text{RED}$ do
        $s \leftarrow \text{EDSM-COUNT}(\text{MERGE}(q_r, q_b, \mathcal{A}), S_+, S_-)$;
        if $s > -\infty$ then altsonemerge $\leftarrow$ true
        if $s > bs$ then $bs \leftarrow s; \overline{q_r} \leftarrow q_r; \overline{q_b} \leftarrow q_b$
      end
      if not altsonemerge then /* no merge is possible */
        PROMOTE($q_b, \mathcal{A}$); promotion $\leftarrow$ true;
      end
    end
  end
  if not promotion then /* we can merge */
    $\text{Blue} \leftarrow \text{Blue} \setminus \{\overline{q_b}\}$; $\mathcal{A} \leftarrow \text{MERGE}(\overline{q_r}, \overline{q_b}, \mathcal{A})$
  end
end
for $x \in S_+$ do $\mathbb{F}_{\mathcal{A}} \leftarrow \mathbb{F}_{\mathcal{A}} \cup \{\delta(q, x)\}$;
for $x \in S_-$ do $\mathbb{F}_{\mathcal{R}} \leftarrow \mathbb{F}_{\mathcal{R}} \cup \{\delta(q, x)\}$;
return $\mathcal{A}$
```

to be parsed. If, by doing that merge, a conflict arises (a negative string is accepted or a positive string is rejected) the score is -inf. The merge with the highest score is chosen.

The corresponding algorithm (Algorithm EDSM, 14.5) is given with a specific counting scheme (Algorithm EDSM-COUNT, 14.4). The merging function is exactly the one (Algorithm 12.11) introduced in Section 12.4.

### Example 14.5.1

$S_+ = \{a, aaa, bba, abab\}$
$S_- = \{ab, bb\}$

Consider the DFA represented in Figure 14.11. States $q_a$ and $q_a$ are RED, whereas states $q_b$ and $q_{ab}$ are BLUE.

![](img/95878dcde648d53d16168218a2f181c3_310_0.png)

Fig. 14.11. The DFA before attempting a merge.

![](img/95878dcde648d53d16168218a2f181c3_310_1.png)

Fig. 14.12. The DFA after the promotion of q_ab.

State q_ab is now selected and the counts are computed:

+   EDSM-COUNT(MERGE(q_1, q_ab, A)) = -∞, because this consists of merging q_ab with q_abab.

+   EDSM-COUNT(MERGE(q_a, q_ab, A)) = -∞, because this consists of merging q_a with q_ab.

Therefore a promotion takes place: since we have a BLUE which cannot be merged, the DFA is updated with state q_ab promoted to RED (see Figure 14.12).

Suppose instead state b was selected. The counts are now different:

+   EDSM-COUNT(MERGE(q_1, q_b, A)) = 2

+   EDSM-COUNT(MERGE(q_a, q_b, A)) = 3

In this case, the merge between q_a and q_b would be selected.

There are different ways to perform the possible operations but what characterises the evidence-driven state-merging techniques is that one should be careful to always check first if some promotion is possible.

A different idea is to use a heuristic to decide before testing consistency in what order the merges should be checked. This is of course cheaper, but the problem is that promotion is then hard to detect. In practice this approach (called data-driven) has not proven to be successful, at least in the deterministic setting. When trying to learn probabilistic automata, it seems that data-driven state merging is a good option.

## 14.6 Graph colouring and constraint satisfaction

The PTA can be seen as a graph for which the goal is to obtain a colouring of the nodes respecting a certain number of conditions. These conditions can be described as constraints, and again the nodes of the graph have to be valued in a way satisfying a set of constraints. Alas these constraints are dynamic (some constraints will depend on others).

There are too many options to mention them all here; we just describe briefly how we can convert the problem of learning a DFA from an informed sample $\langle S_+, S_- \rangle$ into a constraint satisfaction question.

We first build the complete prefix tree acceptor PTA($S_+, S_-$) using Algorithm 12.1, page 239. Let us suppose the PTA has $m$ states.

Now consider the graph whose nodes are the states of the PTA and where there is an edge between two nodes/states $q$ and $q'$ if they are incompatible, i.e. they cannot be merged. Then the problem is to find a colouring of the graph (no two adjacent nodes can take the same colour) with a minimum number of colours.

An alternative problem whose resolution can provide us with a partition is that of building cliques in the graph of consistency.

Technically things are a little more complex, since the constraints are dynamic: choosing to colour two nodes with a given colour corresponds to merging the states, with the usual problems relating to determinism.

Nevertheless there are many heuristics that have been tested for these particular well-known problems.

Let us model the problem further. We consider (given the PTA) $m$ variables $X_1, \dots, X_m$, and $n$ possible values $1, \dots, n$, corresponding to the $n$ states of the target automaton (which supposes we take an initial gamble on the size of the intended target).

One can describe three types of constraints:

- global constraints: $q_i \in \mathbb{F}_k, q_j \in \mathbb{F}_k \implies X_i \neq X_j$,
- propagation constraints: $X_k \neq X_i \land \delta(q_i, a) = q_k \land \delta(q_j, a) = q_j \implies X_i \neq X_j$.
- deterministic constraints: $\delta(q_i, a) = q_j \land \delta(q_k, a) = q_j \implies [X_i = X_k \iff X_j = X_j]$.

Note that the deterministic constraints are dynamic: they will only be used when the algorithm starts deciding to effectively colour some states.

Among the different systems used to get around such constraints, conflict diagnosis (using intelligent backtracking) has been used.

### Example 14.6.1

Consider the PTA represented in Figure 14.13. Then a certain number of initial global constraints can be established. If we denote by $(X_i, X_j)$ the constraint: "$q_i$ and $q_j$ cannot be merged”, we have by taking all pairs of states, one being accepting and the other rejecting:

![](img/95878dcde648d53d16168218a2f181c3_311_0.png)

Fig. 14.13 PTA ((aa, 1) (aba, 0) (bba, 1) (ab, 0) (abab, 1)).

![](img/95878dcde648d53d16168218a2f181c3_312_0.png)

Fig. 14.14. PTA ((aa, 1) (aab, 0) (bba, 0) (ab, 0) (aab, 1)).

Initial constraints: \((X_{aa}, X_{ab}), (X_{aa}, X_{aba}), (X_{ab}, X_{ab}), (X_{abab}, X_{aba}), (X_{bba}, X_{ba}), (X_{bba}, X_{aba})\).

We can now represent some of the propagation constraints, where we use the rule \((X_{ua}, X_{va}) \Longrightarrow (X_u, X_v)\).
This, when propagated, gives us \((X_a, X_{ab}), (X_{ab}, X_{bb}), (X_a, X_b), (X_a, X_{aba}), (X_a, X_{ab})\).

## 14.7 Exercises

- 14.1 Write the different missing algorithms for the genetic algorithms.
- 14.2 Find a difficult language to identify with a genetic algorithm.
- 14.3 The definition of the value function \(v\) for the Tabu search method is very naive. Can we do better?
- 14.4 Find a difficult language to identify with the Tabu search algorithm, using a fixed \(k\).
- 14.5 If the target is a complete automaton, then the MDL algorithm will perform poorly. Why?
- 14.6 What would be a good class of DFAs for the MDL algorithm? Hint: one may want to have large alphabets but only very few transitions. A definition in the spirit of Definition 4.4.1 (page 84) may be a good idea.
- 14.7 Using the same data as in Section 14.4, run the MDL algorithm with a score function that ignores the size of the alphabet, i.e. \(sc(A, S_+) = ||A|| + \sum_{w \in S_+} ch(w)\).
- 14.8 Conversely, let us suppose we intend to represent the automaton as a table with three entries (one for the alphabet and two for the states). Therefore we could choose \(sc(A, S_+) = ||A|| \cdot |\Sigma| + \sum_{w \in S_+} ch(w)\).
- 14.9 In Algorithm EDSM, the computation of the scores is very expensive. Can we combine the data-driven and evidence-driven approaches in order to not have to compute all the scores to be able to discover the promotion situations?
- 14.10 In Algorithm EDSM, once \(sc(q, q', A)\) is computed as \(-\infty\), does it need to be recomputed? Is there any way to avoid such expensive recomputations?
- 14.11 Build the set of constraints corresponding to the PTA represented in Figure 14.14.
