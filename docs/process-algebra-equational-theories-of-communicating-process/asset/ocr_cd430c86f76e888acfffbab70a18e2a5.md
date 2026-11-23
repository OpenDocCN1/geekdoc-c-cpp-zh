variables as constrained variables. This latter notion of expressiveness originates from ACP-style process algebra, whereas the notion of expressiveness defined in Definition 5.7.2 finds its origins in CCS-style process theory.

**Definition 5.7.5 (Definability)** Let T be a process theory without recursion. A process is some model of theory T is definable (over T) if and only if it is the unique solution (of some designated recursion variable) of a guarded recursive specification over the signature of theory T. A process is finitely definable if and only if it is the unique solution of a finite guarded recursive specification over the signature of T, i.e., a guarded recursive specification with a finite number of equations.

In the remainder, for simplicity, the recursion variable of the considered recursive specification for which a process is a solution is sometimes left implicit.

Finite definability is introduced because it is of particular interest whether or not a process can be defined via a finite guarded recursive specification. In the previous section, it was for example claimed that the stack process is not finitely definable over BSP(A). The next section returns to the notion of finite definability in some more detail.

Definition 5.7.5 (Definability) raises the question whether, when returning to the algebra of countable computable processes P(BSP(A))/<->, all these processes are definable over BSP(A). It turns out that this is not the case. Observe that the proof of Theorem 5.7.3 (Countable computable transition systems) uses unguarded recursion. It can be shown that this use of unguarded recursion is essential.

Recall Definition 3.1.16 (Finitely branching transition system).

**Definition 5.7.6 (Finitely branching process)** A finitely branching process is an equivalence class of computable transition systems under bisimilarity containing at least one finitely branching transition system as a representative.

Note that this definition allows infinitely branching transition systems are elements of the equivalence class defining a finitely branching process. Since any such infinitely branching transition system is bisimilar to a finitely branching one, the corresponding process essentially has finitely many outgoing transitions in each state. Also observe that a finitely branching process is necessarily countable. This follows from the fact that a transition system is defined as a reachable subspace of a transition-system space (see Definition 3.1.5). With finitely many outgoing transitions per state, only a countable number of states can be reached.