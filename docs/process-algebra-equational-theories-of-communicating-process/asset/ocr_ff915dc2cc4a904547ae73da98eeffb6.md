![](bbox=[0.18, 0.08, 0.75, 0.29])

Fig. 8.8. Another example of rooted branching bisimilar transition systems.

Rooted branching bisimilarity turns out to be an equivalence relation.

# **Theorem 8.2.8 (Equivalence)** Rooted branching bisimilarity is an equivalence relation.

*Proof* The relations that prove that branching bisimilarity is an equivalence also prove that rooted branching bisimilarity is an equivalence.

# **Theorem 8.2.9 (Relation between bisimilarity notions)** The following relations hold between the three semantic equivalences introduced so far in Chapter 3 and this chapter:

\(\leftrightarrows \subseteq \leftrightarrows_{rb} \subseteq \leftrightarrows_b\).

*Proof* Suppose that \(p \leftrightarrows q\), i.e., \(p\) and \(q\) are strongly bisimilar. By definition this means that there exists a strong bisimulation relation \(R\) such that \((p, q) \in R\). Using the facts that \(s \xrightarrow{a} t\) implies \(s \xrightarrow{(a)} t\) and that \(t \to t\) always holds in every strong bisimulation is also a branching bisimulation relation. Equally obvious is that every strong bisimulation relation \(R\) satisfies the root conditions for each of its elements. Therefore, the strong bisimulation relation \(R\) witnessing the bisimilarity of \(p\) and \(q\) is also a rooted branching bisimulation relation for \(p\) and \(q\). This proves \(\leftrightarrows \subseteq \leftrightarrows_{rb}\).

Suppose that \(p \leftrightarrows_{rb} q\), i.e., \(p\) and \(q\) are rooted branching bisimilar. Then, by definition, there is a rooted branching bisimulation relation \(R\) such that \((p, q) \in R\). Since \(R\) is also a branching bisimulation, \(p\) and \(q\) are branching bisimilar: \(p \leftrightarrows_b q\). This proves that \(\leftrightarrows_{rb} \subseteq \leftrightarrows_b\).