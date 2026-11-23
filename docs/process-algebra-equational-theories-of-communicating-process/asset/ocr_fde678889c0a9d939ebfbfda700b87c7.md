Definition 2.4.1 (Term rewriting system) A term rewriting system is a tuple \((\Sigma, R)\), where \(\Sigma\) is a signature and \(R\) is a set of rewrite rules. Let \(V\) be some set of variables. A rewrite rule is a pair \((t_1, t_2)\) of terms over the signature \(\Sigma\) (\(t_1, t_2 \in \mathcal{T}(\Sigma, V)\)) such that \(t_1\) is not just a variable in \(V\) and such that every variable that occurs in \(t_2\) also occurs in \(t_1\). Usually, a rewrite rule \((t_1, t_2)\) is written \(t_1 \rightarrow t_2\).

Example 2.4.2 (Term rewriting system) Consider again Example 2.2.5 and equational theory \(T_1\) of Table 2.1. Consider the following derivation (showing that \(2+2=4\)):

a(s(s(0)), s(s(0))) = 
a(s(s(s(0))), s(0))) = 
s(a(s(s(0)), 0))) = 
s(s(s(s(0)))).

As already mentioned, the equations of the equational theory in Table 2.1 appear to have a certain direction when applied in this derivation: when when from left to right they simply terms; they reduce them. Writing \(\rightarrow\) instead of \(=\), the term rewriting system of Table 2.3 is obtained.

| TRS1 |
| :--- |
| constant: 0; unary: s; binary: a, m; |
| x, y; |
| a(x, 0) → x |
| a(x, s(y)) → s(a(x, y)) |
| m(x, 0) → 0 |
| m(x, s(y)) → a(m(x, y), x) |

Table 2.3. The term rewriting system \(TRS_1 = (\Sigma_1, R_1)\).

Definition 2.4.3 (One-step reduction relation) Let \((\Sigma, R)\) be a term rewriting system and \(V\) some set of variables. The one-step reduction relation \(\rightarrow\) on terms in \(\mathcal{T}(\Sigma, V)\) is the smallest relation that satisfies the following:

+   (i) \(R \vdash\rightarrow\),
+   (ii) for any terms \(s, t \in \mathcal{T}(\Sigma, V)\) and substitution \(\sigma : V \rightarrow \mathcal{T}(\Sigma, V)\),
+   \(s \rightarrow t\) implies \(s[\sigma] \rightarrow t[\sigma]\), and
+   (iii) for any n-ary function symbol \(f \in \Sigma\), terms \(s_1, \dots, t_n \in \mathcal{T}(\Sigma, V)\), and natural number \(i\) such that \(1 \le i \le n\), \(t_1 \rightarrow s\) implies \(f(t_1, \dots, t_{i-1}, t_i, t_{i+1}, \dots, t_n) \rightarrow f(t_1, \dots, t_{i-1}, s, t_{i+1}, \dots, t_n)\).