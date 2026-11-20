Proof. Let $H(w) = N(w) \setminus L(w) = \{z \in N(w) : d(z) > d(w)\}$.

\(\begin{aligned} \Pr[w \notin S' \mid w \in S] &= \Pr[H(w) \cap S \neq \emptyset \mid w \in S] \\ &\le \sum_{z \in H(w)} \Pr[z \in S \mid w \in S] \\ &\le \sum_{z \in H(w)} \frac{\Pr[z \in S, w \in S]}{\Pr[w \in S]} \\ &= \sum_{z \in H(w)} \frac{\Pr[z \in S]\Pr[w \in S]}{\Pr[w \in S]} \text{ using pairwise independence} \\ &= \sum_{z \in H(w)} \Pr[z \in S] \\ &= \sum_{z \in H(w)} \frac{1}{2d(z)} \\ &\le \sum_{z \in H(w)} \frac{1}{2d(v)} \\ &\le \frac{1}{2}. \end\}\)

From Lemmas [3] and [4] we get the following result that GOOD vertices are likely to be deleted.

# **Lemma 5.** If $v$ is $GOOD$ then $\Pr[v \in N(S')] \ge \alpha$

Proof. Let $V_G$ denote the GOOD vertices. We have

\(\begin{aligned} \Pr[v \in N(S') \mid v \in V_G] \\ &= \Pr[N(v) \cap S' \neq \emptyset \mid v \in V_G] \\ &= \Pr[N(v) \cap S' \neq \emptyset \mid N(v) \cap S \neq \emptyset, v \in V_G]\Pr[N(v) \cap S \neq \emptyset \mid v \in V_G] \\ \ge \Pr[w \in S' \mid w \in N(v) \cap S, v \in V_G]\Pr[N(v) \cap S \neq \emptyset \mid v \in V_G] \\ \ge (1/2)(2\alpha) \text{ by Lemmas [4] and [3]} \\ &= \alpha. \end\}\)

Since vertices in $N(S')$ are deleted, an immediate corollary of Lemma [5] is the following.

# **Corollary 6.** If $v$ is $GOOD$ then the probability that $v$ gets deleted is at least $\alpha$.

Finally, from Corollary [6] we can easily prove Lemma [2], which was our main task remaining in the analysis of the RNC algorithm.