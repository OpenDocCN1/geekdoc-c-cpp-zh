# 5.5 Recursion principles

Thus, for any natural number \( n \in \mathbf{N} \),

\( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \pi_k(X_1) = a''0 = \pi_k(X_2) \).

Using AIP gives

\( ((\text{BSP} + \text{PR})_{\text{rec}} + \text{AIP})(A) \vdash X_1 = X_2 \).

Unfortunately, the principle AIP is not valid in the term model of theory \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \). It does hold in the term model of \( (\text{BSP} + \text{PR})(A) \), but that model is not very interesting because not all recursive specifications have a solution in that model. The proof of the following theorem uses a new notation, \( \sum \), which generalizes the choice operator + to a choice between an arbitrary number of processes.

**Notation 5.5.19 (Generalized choice)** Let \( I \subset \mathbf{N} \) be some finite index set of natural numbers, \( j \in \mathbf{N} \setminus I \) a fresh index not in \( I \), and \( t_i \), for all \( i \in I \cup \{j\} \), arbitrary terms in some process theory containing the choice operator +.

\( \sum_{i \in \emptyset} t_i \equiv 0 \quad \text{and} \quad \sum_{i \in I \cup \{j\}} t_i \equiv t_i + \sum_{i \in I} t_i \).

At this point, the above notation is simply an abbreviation. In Chapter 10, a true choice quantifier, i.e., the quantifier corresponding to the binary operator + with 0 as its identity element, is added as an operator in process theories.

**Theorem 5.5.20 (In-)-validity of AIP)** Principle AIP is valid in \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \) and it is not valid in \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie / \bowtie} \). That is, \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \models \text{AIP} \) and \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie / \bowtie} \models \text{AIP} \).

**Proof** First, it is proven that recursion principle AIP holds in the term model \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \). Let \( p \) and \( q \) be closed \( (\text{BSP} + \text{PR})(A) \)-terms such that \( \pi_k(p) \bowtie \pi_k(q) \), for all natural numbers \( n \in \mathbf{N} \). It has to be proven that \( p \bowtie q \). From Theorem 4.5.4 (Bounded depth), it follows that there exist natural numbers \( n_1 \) and \( n_2 \) such that, for all \( k_1 \ge n_1 \) and \( k_2 \ge n_2 \), \( (\text{BSP} + \text{PR})(A) \vdash \pi_{k_1}(p) = p \) and \( (\text{BSP} + \text{PR})(A) \vdash \pi_{k_2}(q) = q \). Hence, for all \( k \ge \max(n_1, n_2) \), \( \pi_k(q) \bowtie q \). Recall the assumption that \( \pi_k(p) \bowtie \pi_k(q) \) for all \( n \in \mathbf{N} \). Taking an arbitrary \( n' \ge \max(n_1, n_2) \), it follows that \( p \bowtie \pi_{n'}(p) \bowtie \pi_{n'}(q) \bowtie q \). Hence, the principle AIP is valid in the model \( \text{P}((\text{BSP} + \text{PR})(A))_{\bowtie} \).

Second, it is shown that principle AIP is not valid in the term model \( \text{P}((\text{BSP} + \text{PR})_{\text{rec}}(A))_{\bowtie / \bowtie} \). Consider the recursive specifications \( \{X_n = a''0 + X_{n+1} \mid n \in \mathbf{N}\} \) and \( \{Y = a.Y\} \). As in Example 5.5.18 (AIP), it can be shown that \( (\text{BSP} + \text{PR})_{\text{rec}}(A) \vdash \)