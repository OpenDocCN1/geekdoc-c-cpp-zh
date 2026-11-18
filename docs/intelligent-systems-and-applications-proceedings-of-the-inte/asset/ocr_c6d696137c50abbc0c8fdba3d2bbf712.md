![](bbox=[0.3, 0.08, 0.7, 0.23])

(a) a series-parallel graph G

![](bbox=[0.2, 0.26, 0.8, 0.44])

(b) its corresponding parsing tree T.

Fig. 2. A parsing tree T of the series-parallel graph G.

strategy. Let \((\alpha, \beta)\)-independent dominating set of a series-parallel graph \(G'\) with terminals \(\alpha\) and b, for \(\alpha, \beta \in \{1, 01, 00\}\), be an independent dominating set D of

\(\begin{cases} G' - \{a\} & \text{if } \alpha \neq 00 \text{ and } \beta \neq 00, \\ G' - \{a\} & \text{if } \alpha = 00 \text{ and } \beta \neq 00, \\ G' - \{b\} & \text{if } \alpha \neq 00 \text{ and } \beta = 00, \\ G' - \{a, b\} & \text{if } \alpha = 00 \text{ and } \beta = 00, \end{cases}\)

such that

\(\begin{cases} a \in D & \text{if } \alpha = 1 \\ a \notin D \text{ and } N(a) \cap D \neq \emptyset & \text{if } \alpha = 01 \\ N[a] \cap D = \emptyset & \text{if } \alpha = 00 \end{cases}\)

and

\(\begin{cases} b \in D & \text{if } \beta = 1 \\ b \notin D \text{ and } N(b) \cap D \neq \emptyset & \text{if } \beta = 01 \\ N[b] \cap D = \emptyset & \text{if } \beta = 00. \end{cases}\)