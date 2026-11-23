+   (i) \(\rightarrow S \times S \times L\) is the set of transitions;
+   (ii) \(\downarrow S\) is the set of terminating or final states.

The notation \(s \xrightarrow{a} t\) is used for \((s, a, t) \in \rightarrow\). It is said that \(s\) has an \(a\)-step to \(t\). Notation \(s \downarrow\) is used for \(s \downarrow\), and it is often said that \(s\) has a (successful) termination option; \(s \not\downarrow\) is denoted \(s \not\downarrow\). The fact that for all states \(t \in S\), it holds that \((s, a, t) \notin \rightarrow\), is abbreviated as \(s \xrightarrow{a} \not\rightarrow\). It is also said that \(s\) does not have an \(a\)-step.

![](bbox=[0.2, 0.26, 0.8, 0.58])

Fig. 3.1. An example of a transition-system space.

**Example 3.1.2 (Transition-system space)** Consider Figure 3.1. It visualizes a transition-system space with eleven states, depicted by circles. Terminating states are marked with a small outgoing arrow. Transitions are visualized by labeled arrows connecting two states.

In the remainder, assume that \((S, L, \rightarrow, \downarrow)\) is a transition-system space. Each state \(s \in S\) can be identified with a transition system that consists of all states and transitions reachable from \(s\). The notion of reachability is defined by generalizing the transition relation to sequences of labels, called words. The set of all words consisting of symbols from some set \(A\) is denoted \(A^*\).

**Definition 3.1.3 (Reachability)** The reachability relation \(\rightarrow^* \subseteq S \times L^* \times S\) is defined inductively by the following clauses: