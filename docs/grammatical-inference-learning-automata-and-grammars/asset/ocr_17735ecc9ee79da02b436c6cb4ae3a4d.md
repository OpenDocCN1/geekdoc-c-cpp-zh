![](bbox=[0.226, 0.093, 0.773, 0.208])

Fig. 11.2. Automaton learnt from sample S = {a, aa, abba, abbbba}.

![](bbox=[0.156, 0.283, 0.353, 0.393])

(a) k = 1.

![](bbox=[0.382, 0.283, 0.853, 0.393])

(b) k = 2.

![](bbox=[0.113, 0.463, 0.823, 0.603])

(c) k = 6.

Fig. 11.3. Alternative automata learnt from the sample S = {a, aa, abba, abbbba}.

# Proposition 11.1.3

+   - \(\mathbf{A}_{k+1} - \mathcal{TSS}(S) \subseteq \mathbf{A}_k - \mathcal{TSS}(S)\),
+   - \(\forall k > \max\{|x| : x \in S\}, \mathbf{A}_k - \mathcal{TSS}(S) = S\),
+   - If \(Y \subseteq S\), then \(\mathbf{A}_k - \mathcal{TSS}(Y) \subseteq \mathbf{A}_k - \mathcal{TSS}(S)\).

Proof Let \(I_{k+1}\) (resp. \(F_{k+1}\) and \(T_{k+1}\)) denote the sets obtained by \(\mathbf{A}_{k+1} - \mathcal{TSS}(S)\) and \(I_k\) (resp. \(F_k\) and \(T_k\)) those by \(\mathbf{A}_k - \mathcal{TSS}(S)\). There are fewer allowed prefixes (resp. suffixes or substrings) in \(I_{k+1}\) (resp. \(F_{k+1}\) and \(T_{k+1}\)) than in \(I_k\) (resp. \(F_k\) and \(T_k\)). Therefore, the smaller the value of \(k\), the more the algorithm generalises. The second point is a direct consequence of the construction provided in Proposition 11.1.1. The third item corresponds to the fact that the algorithm simply counts what it sees. Therefore, if during learning, a prefix, a suffix or a substring is found, the algorithm generalises further.