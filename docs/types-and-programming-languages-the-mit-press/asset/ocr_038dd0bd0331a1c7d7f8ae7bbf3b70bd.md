# # A Solutions to Selected Exercises

3.2.4 SOLUTION: \(|S_{i+1}| = |S_i|^3 + |S_i| \times 3 + 3\), and \(|S_0| = 0\). So \(|S_3| = 59439\).

3.2.5 SOLUTION: A straightforward inductive proof does the trick. When \(i = 0\), there is nothing to prove. Next, supposing that \(i = j + 1\), for some \(j \ge 0\), and that \(S_j \subseteq S_i\), we must show that \(S_i \subseteq S_{i+1}\)--that is, for any term \(t \in S_i\), we must show \(t \in S_{i+1}\). So suppose we have \(t \in S_i\). By the definition of \(S_i\) as the union of three sets, we know that \(t\) must have one of three forms:

+   1. \(t \in \{\text{true}, \text{false}, 0\}\). In this case, we obviously have \(t \in S_{i+1}\), by the definition of \(S_{i+1}\).

+   2. \(t = \text{succ } t_1\), \(\text{pred } t_1\), or \(\text{iszero } t_1\), where \(t_1 \in S_j\). Since \(S_j \subseteq S_i\) by the induction hypothesis, we have \(t_1 \in S_i\), so \(t \in S_{i+1}\) by definition of \(S_{i+1}\).

+   3. \(t = \text{if } t_1 \text{ then } t_2 \text{ else } t_3\), where \(t_1, t_2, t_3 \in S_j\). Again, since \(S_j \subseteq S_i\) by the induction hypothesis, we have \(t \in S_{i+1}\), by the definition of \(S_{i+1}\).

3.3.4 SOLUTION: (We give the argument just for the depth-induction principle; the others are similar.) We are told that, for each term \(s\), if \(P(r)\) for all \(r\) with smaller depth than \(s\), then \(P(s)\); we must now prove that \(P(s)\) holds for all \(s\). Define a new predicate \(Q\) on natural numbers as follows:

```
\(Q(n) = \forall s \text{ with } \text{depth}(s) = n. P(s)\)
```

Now use natural number induction (2.4.2) to prove that \(Q(n)\) holds for all \(n\).

3.5.5 Solution: Suppose \(P\) is a predicate on derivations of evaluation statements. If, for each derivation \(D\), given \(P(C)\) for all immediate subderivations \(C\) we can show \(P(D)\), then \(P(D)\) holds for all \(D\).