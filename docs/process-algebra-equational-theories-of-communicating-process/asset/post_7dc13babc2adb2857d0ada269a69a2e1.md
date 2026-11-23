
## Exercises

### **5.7.1** Consider the following recursive specifications. Recall the $n$-fold action-prefix notation of Notation 4.6.6.

- (a) $E = (X_n = X_{n+1} + a.Y \mid n \in \mathbb{N}) \cup (Y = 1)$;

- (b) $F = (X_n = X_{n+1} + a.Y \mid n \in \mathbb{N}) \cup (Y = a.Y)$.

These recursive specifications specify processes $\mu X_0.E$ and $\mu X_0.F$ in the standard term model of BSP$_{rec}(A)$ (which means that both these processes are expressible in theory BSP$_{rec}(A)$). Which of these processes are also finitely definable over theory BSP($A$)? Either give a guarded finite recursive specification to show that a process is definable, or give an (informal) argument why such a specification does not exist.

## 5.8 Regular processes

The previous section has introduced the notion of finite definability. A process is finitely definable over some given theory if and only if it is the unique solution of a finite guarded recursive specification over the signature of that theory. In Chapter 3, the notion of a regular transition system had been introduced, see Definition 3.1.15, which captures precisely all finite transition systems. In light of Theorem 5.7.7 (Processes definable over BSP($A$)), note that the regular transition systems form a subset of the finitely branching transition systems, and that finite definability is a restriction of definability. These observations suggest that it is interesting to have a closer look at the relation between regular transition systems and finite definability. It turns out that the regular transition systems can be captured precisely by all guarded recursive specifications.

### Definition 5.8.1 (Regular process)

A regular process is an equivalence class of computable transition systems under bisimilarity containing at least one regular transition system as a representative.

The definition allows non-regular transition systems as representatives of regular processes, which is in line with the earlier definitions of countable and finitely branching processes. Since any such non-regular transition system is bisimilar to a regular one, the corresponding process has finitely many states and transitions, which is the essence of regularity.

### Theorem 5.8.2 (Regular processes)

A computable process is regular if and only if it is finitely definable over BSP($A$).

Proof Consider the implication from left to right. A regular process has a regular transition system $s$ as a representative. Enumerate the states of $s$ as $s_i$ with index $i = 0, 1, ..., n - 1$, where $n$ is the number of states of $s$. Enumerate the transitions of each state $s_i$ with index $k = 0, 1, ..., n_i - 1$, where $n_i$ is the number of outgoing transitions of state $s_i$. Assume that transition $k$ leaving state $s_i$ has label $a_{ik}$ and that it goes to state $s_{j(i,k)}$. Let recursive specification $E$ over variables $X_i$, where variable $X_i$ corresponds to state $s_i$, contain for each variable $X_i$, equation

```
X_i = \sum_{k=0}^{n_i-1} a_{ik} X_{j(i,k)}.
```

with an additional 1 summand if $s_i$ has a termination option. The deduction system of Table 5.2 yields transition system $s$ for recursive specification $E$. Since $E$ is guarded, finite, and defined over the signature of BSP($A$), and since $\mathbb{P}(\text{BSP}(A))/\leftrightarrow_\tau$ satisfies RSP, the process represented by $s$ is a unique solution for $E$ and therefore finitely definable over BSP($A$).

Consider the implication from right to left. Assume a process $p$ is the unique solution of a finite guarded recursive specification $E$ over the signature of BSP($A$). It follows from Theorem 5.7.7 (Processes definable over BSP($A$)) that $p$ is finitely branching. The deduction system of Table 5.2 implies that every state of the transition system defined by $E$ is a subterm of one of the right-hand sides of the equations in $E$. As $E$ has only finitely many equations, there are finitely many such subterms, and hence the transition system has finitely many states. As a consequence, the transition system is regular, which means that process $p$ is regular.

Consider again the stack process of Section 5.6. Since the given recursive specification is guarded, the stack is definable over BSP($A$). However, it is not finitely definable, as already claimed in Section 5.6 and shown in Exercise 5.8.1. This implies that a stack is not a regular process.

Given the importance of regular processes, let process theory $\text{BSP}_{\text{gfrec}}(A)$, term algebra $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))$, and process algebra $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ be the theory, term algebra, and term model obtained by extending the basic theory BSP($A$) with constants only for guarded finite recursive specifications. Theory $\text{BSP}_{\text{gfrec}}(A)$ and its model $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ can be considered as an equational theory and an algebra of regular processes. Note that the proof of Theorem 5.8.2 implies that all the processes in the algebra of regular processes $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$ contain in fact only regular transition systems as representatives, leading to the following corollary.

### Corollary 5.8.3 (Regular transition systems)

A transition system $p$ is an element of the term algebra $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))$ if and only if $p$ is regular.

This corollary confirms the observation made in Example 4.3.2 (Transition systems for closed MPT(A)-terms) that all transition systems corresponding to closed MPT(A)-terms are regular, because all closed MPT(A)-terms are closed $\text{BSP}_{\text{gfrec}}(A)$-terms. Note that the algebra of countable computable processes $\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_\tau$, obviously, contains all regular processes, but that in $\mathbb{P}(\text{BSP}_{\text{rec}}(A))/\leftrightarrow_\tau$, different from $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$, regular processes may contain non-regular transition systems as representatives.

Since regularity and (finite) definability are so closely related, it is interesting to have a look at the validity of the recursion principles of Section 5.5 in the algebra of regular processes $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$. Since principles AIP and AIP$^-$ are only meaningful in a context with projection operators, consider theory (BSP + PR)$_{\text{gfrec}}(A)$, a basic process theory with projection and guarded finite recursion, and its term model $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$. The proof of Theorem 5.8.2 (Regular processes) carries over to this setting, showing that $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ is isomorphic to the algebra of regular processes $\mathbb{P}(\text{BSP}_{\text{gfrec}}(A))/\leftrightarrow_\tau$. Obviously, $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ is a model of BSP($A$). It does not satisfy RDP and RDP$^-$, however, because the guarded recursive specification given for the stack in Section 5.6 does not have a solution in $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ (see Exercise 5.8.1). In fact, the observation that the algebra of regular processes does not satisfy principles RDP$^-$ and RDP corresponds to the observation that regular processes form a strict subclass of the definable and countable computable processes, respectively. The algebra of regular processes does satisfy AIP, AIP$^-$, and RSP. Since any regular process in $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ can be specified via a (finite) guarded recursive specification, Theorem 5.5.23, that shows the validity of recursion principle AIP$^-$ in the term model $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$, shows that the more general principle AIP, formulated for all $(\text{BSP + PR})_{\text{gfrec}}(A)$-terms, is valid in the algebra $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$. Theorem 5.5.29 (Relation between the recursion principles) then implies that algebra $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ also satisfies AIP$^-$ and RSP.

### Theorem 5.8.4 (Regular processes and the recursion principles)

The algebra of regular processes $\mathbb{P}((\text{BSP + PR})_{\text{gfrec}}(A))/\leftrightarrow_\tau$ does not satisfy recursion principles RDP and RDP$^-$ but it does satisfy AIP, AIP$^-$, and RSP.

For readers familiar with automata theory (see e.g. (Linz, 2001)), the results of this section can be rephrased as follows. Finite non-deterministic automata
