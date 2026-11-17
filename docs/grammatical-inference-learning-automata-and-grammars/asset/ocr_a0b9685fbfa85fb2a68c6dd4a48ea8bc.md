are positive) or purely negative (all literals are negative). A clause is **pure** if it is either positive (each literal \( I_j \) is positive: \( C_i \in C_P \Longleftrightarrow \forall I_j \in C_i, I_j = x_k \)) or negative (each literal \( I_j \) is negative: \( C_i \in C_N \Longleftrightarrow \forall I_j \in C_i, I_j = \overline{x_k} \)).

+   **Name:** SAT0
+   **Instance:** A set of variables \( U = \{x_1, ..., x_n\} \), a collection \( \mathbb{C} = \{C_1, ..., C_m\} \) of pure clauses over \( U \), with \( \mathbb{C} = C_P \cup C_N \).
+   **Question:** Does there exists an evaluation \( \phi \) of \( U \) that satisfies all clauses?

It is straightforward to transform a normal clause into two pure clauses by introducing a new variable: \( C_i = x_{i1} \lor ... \lor x_{ij} \lor \overline{x_{i,j+1}} \lor ... \lor \overline{x_{im}} \) becomes \( x_{i1} \lor ... \lor x_{ij} \lor x_{im+1} \) and \( \overline{x_{i,j+1}} \lor ... \lor \overline{x_{im}} \lor \overline{x_{im+1}} \) and \( C_i \) is satisfied if and only if the two new clauses are both satisfied.

The obtained set of clauses is equivalent to the initial one in the sense that they are either both satisfiable or neither one is.

We now reduce SAT0 to SCD.

+   • \( \alpha^n \in S_+ \),
+   • \( \forall k: 1 \le k < n, a^k \in S_-, a^{n+k} \in S_- \),
+   • \( \forall C_i \in C_P, a^{i-1}ba^nb^i \in S_+\) and \( \forall x_j \notin C_i, a^{i-1}ba^{n-j+1} \in S_- \),
+   • \( \forall C_i \in C_N, a^{i-1}ba^nb^i \in S_-\) and \( \forall x_j \notin C_i, a^{i-1}ba^{n-j+1} \in S_- \).

**Claim 1** If \( \mathcal{A} \) is consistent with \( (S_+, S_-) \), \( \mathcal{A} \) has at least \( n+1 \) states. Indeed it is impossible to have \( a^i \) and \( a^j \) leading to the same state (if \( i \neq j \)) because \( a^{i+n-i} \in S_+ \), whereas \( a^{j+n-i} \in S_- \). So \( \mathcal{A} \) is certain to have at least states \( q_a, q_{a^2}, ..., q_{a^n} (= q_\epsilon) \).

**Claim 2** If the set C of clauses is satisfiable, it is satisfied by a valuation \( \phi \). Take clause \( C_i \), and suppose without loss of generality that it is true thanks to the literal \( I_j \) which is either \( x_j \) or \( \overline{x_j} \). Then we merge state \( q_{a^{i-1}b} \) with state \( q_{a^{i-1}} \), and we have \( \delta(q_a, a^{i-1}ba^{n-j+1}) \in F_A \). We therefore (since C is satisfiable) can merge each \( q_{a^{i-1}b} \) with at least one \( q_{a^{i-1}} \) corresponding to the variable whose value satisfies clause \( C_i \).

**Claim 3** If there is an n-state automaton consistent with the sample, since each prefix \( a^k \) corresponds to at least one state, this means that for each \( C_i \), \( q_{a^{i-1}b} \) is merged with a state \( q_{a^{i-1}} \). Therefore we have \( \delta(q_{a^{i-1}b}, a^{n-j+1}) \in F_A \), so we can choose \( x_j = 1 \) if \( C_i \in C_P \), \( x_j = 0 \) if \( C_i \in C_N \) .

Notice that clashes between two merges due to the same variable but corresponding to opposite values are impossible: if \( C_i \in C_P, a^{i-1}ba^nb^i \in S_+ \), and if \( C_k \in C_N, a^{k-1}ba^nb^k \in S_- \). So \( q_{a^{i-1}b} \) and \( q_{a^{k-1}b} \) cannot be merged.

**Claim 4** The reduction is polynomial: the size of \( (S_+, S_-) \) is at most \( n^2 \), and it is simple to construct the learning sample from U and C.

We conclude that SCD is \(\mathcal{NP}\)-complete.