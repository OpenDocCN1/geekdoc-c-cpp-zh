![](bbox=[0.34, 0.08, 0.66, 0.38])

Figure 15.2 A Hasse diagram for $(\mathcal{P}(\{1, 2, 3\}), \subseteq)$

we have $x \in S_2$. Also, since $S_2 \subseteq S_3$ we have $x \in S_3$. That is, if $x \in S_1$ then $x \in S_3$, and consequently $S_1 \subseteq S_3$. $\square$

However, $(\mathcal{P}(S), \subseteq)$ fails to be a totally ordered set. A simple counterexample is any set $S$ with two or more elements. Let $x, y \in S$, where $x \neq y$. It is neither the case that $\{x\} \subseteq \{y\}$ nor that $\{y\} \subseteq \{x\}$.

**Example 15.4** Let $S = \{1, 2, 3\}$. A Hasse diagram for $(\mathcal{P}(S), \subseteq)$ is shown in Figure 15.2.

**Example 15.5** Let $S = \{1, 2, 3\}$ and consider the partially ordered set $(\mathcal{P}(S), \subseteq)$. The set $\{\emptyset, \{1\}, \{1, 3\}\}$ is an increasing sequence. On the other hand, $\{\emptyset, \{1\}, \{1, 3\}, \{2\}\}$ is not an increasing sequence.

**A moment’s thought 15.6** Why is $\{\emptyset, \{1\}, \{1, 3\}\}$ in the above example an increasing sequence? Why is it not the case that $\{\emptyset, \{1\}, \{1, 3\}, \{2\}\}$ is an increasing sequence?

# **Theorem 15.7** For any set $S$, $(\mathcal{P}(S), \subseteq)$ is a cpo.

**Proof** We must show that $\mathcal{P}(S)$ has a least element and that every increasing sequence has a limit which is a point in $\mathcal{P}(S)$. The first property is easily obtained; the least element is $\emptyset$, since $\emptyset \subseteq S'$ for all $S' \in \mathcal{P}(S)$. What is the limit of an increasing sequence in $(\mathcal{P}(S), \subseteq)$? Recall that