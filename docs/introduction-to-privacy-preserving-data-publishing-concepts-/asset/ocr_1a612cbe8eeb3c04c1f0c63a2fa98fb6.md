| | Target P's timestamp | Cracking release | Background release |
|---|---|---|---|
| F-attack | t1 | R1 | R2 |
| C-attack | t1 | R2 | R1 |
| B-attack | t2 | R2 | R1 |
| No attack | t2 | R1 | R2 |

timestamp $t_2$, P does not have a record in $R_1$, so it is impossible to crack P's record in $R_1$ in such a case and there are only three types of attacks.

All these attacks are based on making some inferences about corresponding records. There are many possible assignments of corresponding records that are consistent with the published view $R_1$ and $R_2$, and the adversary's knowledge. Each assignment implies a possibly different underlying data $(D_1, D'_2)$, not necessarily the _actual_ underlying data $(T_1, T_2)$ collected by the data holder. Since all such underlying data $(D_1, D'_2)$ generate the same published $R_1$ and $R_2$, they are all possible to the adversary who knows about the data only through the published $R_1$ and $R_2$. This observation suggests that we should consider only the inferences that we do not depend on a particular choice of a candidate $(D'_1, D'_2)$. First, let us define the space of such candidates underlying data for the published $R_1$ and $R_2$.

Consider a record $r$ in $R_1$ or $R_2$. An _instantiation_ of $r$ is a raw record that agrees with $r$ on the sensitive attribute and specializes $r$ or agrees with $r$ on $QID$. A generator of $(R_1, R_2)$ is an assignment, denoted by $I$, from the records in $R_1 \cup R_2$ to their instantiations such that: for each record $r_1$ in $R_1$, there is a distinct record $r_2$ in $R_2$ such that $I(r_1) = I(r_2)$; $(r_1, r_2)$ is called _buddies_ under $I$. Duplicate records are treated as distinct records. The buddy relationship is _injective_: no two records have the same buddy. Every record in $R_1$ has a buddy in $R_2$ and exactly $|R_1|$ records in $R_2$ have a buddy in $R_1$. If $r_2$ in $R_2$ has a buddy in $R_1$, $(r_1, r_2)$ has timestamp $t_1$; otherwise $I(r_2)$ has timestamp $t_2$. Intuitively, a generator represents an underlying data for $(R_1, R_2)$ and each pair of buddies represent corresponding records in the generator.

# Example 10.4

Refer to $R_1$ and $R_2$ in Table 10.4 and Table 10.5. One generator has the buddies:

+   - $(a_1, b_1)$, assigned to [UK, Lawyer, Flu]
+   - $(a_2, b_2)$, assigned to [UK, Lawyer, Flu]
+   - $(a_3, b_3)$, assigned to [UK, Lawyer, Flu]
+   - $(a_4, b_4)$, assigned to [France, Lawyer, HIV]
+   - $(a_5, b_5)$, assigned to [France, Lawyer, HIV]

$I(b_1)$-$I(b_5)$ have timestamp $t_1$. $b_6$-$b_{10}$ can be assigned to any instantiation.