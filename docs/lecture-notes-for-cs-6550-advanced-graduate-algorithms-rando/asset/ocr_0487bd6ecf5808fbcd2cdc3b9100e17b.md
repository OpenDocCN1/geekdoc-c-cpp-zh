integer for all \( S \subseteq V \):

\(\text{minimize} \sum_{e \in E} c_e x_e\)
\(\text{subject to} \sum_{e \in \delta(S)} x_e \ge f(S), \quad \forall S \subseteq V,\)
\(0 \le x_e \le 1 \quad \forall e \in E.\) (11.17)

Clearly the linear programming relaxation of the survivable network design problem corresponds to the case \(f(S) = \max_{i \in S, j \notin S} r_{ij}\).

We will consider functions \(f\) that are *weakly supermodular*.

**Definition 11.19:** A function \(f : 2^V \to \mathbb{Z}\) is weakly supermodular if \(f(\emptyset) = f(V) = 0\), and for each two sets \(A, B \subseteq V\), one of the following two statements holds:

\(f(A) + f(B) \le f(A \cap B) + f(A \cup B),\) (11.18)
\(f(A) + f(B) \le f(A - B) + f(B - A).\) (11.19)

The function \(f\) that we use for the survivable network design problem falls into this class.

**Lemma 11.20:** The function \(f(S) = \max_{i \in S, j \notin S} r_{ij}\) is weakly supermodular.

Proof. Trivially \(f(\emptyset) = f(V) = 0\). We observe that \(f(S) = f(V - S)\) for any \(S \subseteq V\). Also, for any disjoint \(A, B\), \(f(A \cup B) \le \max\{f(A), f(B)\}\): choose \(i \in A \cup B\) and \(j \notin A \cup B\) attaining the maximum \(\max_{i \in A \cup B, j \notin A \cup B} r_{ij}\) that defines \(f(A \cup B)\). Then either \(i \in A\) and \(j \notin A\) or \(i \in B\) and \(j \notin B\), so that \(\max\{f(A), f(B)\} \ge r_{ij} = f(A \cup B)\). We then observe that \(f\) obeys the following four inequalities:

\(f(A) \le \max(f(A - B), f(A \cap B));\)
\(f(A) = f(V - A) \le \max(f(B - A), f(V - (A \cup B))) = \max(f(B - A), f(A \cup B));\)
\(f(B) \le \max(f(B - A), f(A \cap B));\)
\(f(B) = f(V - B) \le \max(f(A - B), f(V - (A \cup B))) = \max(f(A - B), f(A \cup B)).\)

Then summing together the two inequalities involving the minimum of \(f(A - B)\), \(f(B - A)\), \(f(A \cup B)\), and \(f(A \cap B)\) gives the desired result; so, for instance, if \(f(A - B)\) achieves the minimum of the four values, then we sum the first and last inequalities, which then implies \(f(A) + f(B) \le f(A \cup B) + f(A \cap B)\). \(\square\)

We now state a remarkable theorem that will allow us to obtain a 2-approximation algorithm for the survivable network design problem. We will first show how the theorem gives the approximation algorithm, then turn to the proof of the theorem.

**Theorem 11.21:** For any basic feasible solution \(x\) to the linear program (11.17) such that \(f\) is a weakly supermodular function, there exists some edge \(e \in E\) such that \(x_e \ge 1/2\).

Given the theorem, we have the following rather simple idea for an approximation algorithm for the survivable network design problem: we solve the linear programming relaxation, find all edges whose LP value is at least 1/2, and include them in our solution. We fix the value of these variables to 1, resolve the linear program, and repeat the process until we have a feasible solution to the problem. Intuitively, we are always rounding variables up by at most a factor