
### Theorem 6.4.1
If the equivalence problem for $\mathcal{G}$ is undecidable, then $\mathcal{G}$ is not POLY-CS learnable by an informant.

### Proof

Given any polynomial $p$ there exist two grammars $G_1$ and $G_2$ indistinguishable by strings of size less than $p(||G_1|| + ||G_2||)$; if not the equivalence problem would be decidable. Suppose (for contradiction) that each admits a polynomial characteristic sample: call these respectively $(S_{1+}, S_{1-})$ for $G_1$ and $(S_{2+}, S_{2-})$ for $G_2$. Then what language is inferred from $(S_{1+} \cup S_{2+}, S_{1-} \cup S_{2-})$? Notice that both $G_1$ and $G_2$ are consistent with $(S_{1+} \cup S_{2+}, S_{1-} \cup S_{2-})$. $\square$

### Corollary 6.4.2
For any alphabet $\Sigma$ of size at least 2, the classes $\text{CFG}(\Sigma)$, $\text{LIN}(\Sigma)$ and $\text{NFA}(\Sigma)$ are not POLY-CS learnable.

### Proof

Indeed the equivalence problem is undecidable for context-free grammars and for linear grammars. In the case of $\text{NFA}(\Sigma)$ the equivalence problem is P-space complete, which allows us to use the same argument as in the proof of Theorem 6.4.1. $\square$

## 6.5 Some remarkable automata

We introduce now some constructions that are of particular use in grammatical inference: how to encode parity functions into DFAs, and SAT instances into NFAs. We also show an NFA whose "important" string is of exponential size.

### 6.5.1 Parity automata

A parity function is a Boolean function $p_n : \mathbb{B}^n \rightarrow \mathbb{B}$. It is defined by a Boolean vector $u$ (which we will interpret as a string of length $n$). The function $p_u$ takes a string $w$ as an argument and returns the parity of the number of bits equal to '1' that $w$ has in the positions indicated by $u$. Formally $p_u(w) = \sum_{i=1}^n (u_i \cdot w_i) \mod 2$.

Informally, if the number of 1s in the specified positions is even, the result is '0', and the string is accepted. For example take $n=8$, and $u = 10011011$. Then string $11111111$ does not belong to $L$ since $p_u(11111111) = (1 \cdot 1) + (1 \cdot 0) + (1 \cdot 0) + (1 \cdot 1) + (1 \cdot 1) + (1 \cdot 0) + (1 \cdot 1) + (1 \cdot 1) \mod 2 = 5 \mod 2 = 1$. On the other hand $p_u(01010101) = (0 \cdot 1) + (1 \cdot 0) + (0 \cdot 0) + (1 \cdot 1) + (0 \cdot 1) + (1 \cdot 0) + (0 \cdot 1) + (1 \cdot 1) \mod 2 = 2 \mod 2 = 0$.

These functions are known to be hard to learn in noisy settings; it can be proved that above a certain level of noise, and under cryptographic assumptions, no algorithm can learn parity functions with the guarantee of only a small error.

Another way to express this is that the language recognised by a parity automaton is such that given any string in the language, there are as many chances of remaining inside the language as of getting out of it, as soon as even a bit of noise is added. The sort of noise considered can be noise on labels, on the bits in the string, noise through either the edit distance or the Hamming distance...

![](img/95878dcde648d53d16168218a2f181c3_148_0.png)

Fig. 6.11. Parity function blocks.

![](img/95878dcde648d53d16168218a2f181c3_148_1.png)

Fig. 6.12. Building a parity function automaton.

![](img/95878dcde648d53d16168218a2f181c3_148_2.png)

Fig. 6.13. The parity function automaton encoding function p1101.

The construction of a DFA corresponding to a parity function is done by building blocks corresponding to the positions that count and those that don't. This is shown in Figure 6.11, with the block corresponding to the non-parity position in Figure 6.11(a), and the one corresponding to the parity position in Figure 6.11(b). The parity automaton when joining the blocks is of the type shown in Figure 6.12.

In Figure 6.13 we show the parity function automaton corresponding to selected first, second and fourth bits, that is, to string 1101. Notice that string 1111 is rejected whereas 1001 is accepted.

### 6.5.2 From SAT to NFA

We show here how to reduce an instance of SAT to an NFA such that there is an equivalent NFA with n states if and only if the instance of SAT is satisfiable. We first associate to each clause a sub-automaton. Recall that SAT is defined as:

> **Name:** SAT
> 
> **Instance:** A set of variables \( U = \{x_1, \dots, x_k\} \), a collection \( C_1, \dots, C_m \) of clauses over \( U \).
> 
> **Question:** Does there exist an evaluation \( \phi \) of \( U \) that satisfies all clauses?

![](img/95878dcde648d53d16168218a2f181c3_149_0.png)

Fig. 6.14. A DFA that rejects only strings satisfying the clause \(x_1 \lor \overline{x_3} \lor \overline{x_4}\). State \(q_0\) is not drawn.

Let us first illustrate the reduction through an example: let \(n = 4\) and \(C_i\) the clause \(x_1 \lor \overline{x_3} \lor \overline{x_4}\). We associate with this clause the automaton depicted in Figure 6.14.

More generally, we first build for each clause \(C_i\) a DFA that rejects exactly the strings of length \(n\) corresponding to a set of values that satisfy the clause.

We construct the automaton corresponding to a clause \(C_i\) as follows: \(\mathcal{A}_i = (\Sigma, Q^i, \overline{q_0^i}, \mathbb{F}_A^i, \mathbb{F}_R^i, \delta^i)\) where

- \(Q^i = \{q_k^i : k \le n\} \cup \{\overline{q_k^i} : k \le n\}\).
- \(\mathbb{F}^i_R = \{q^i\}\).
- \(\mathbb{F}^i_A = Q^i \setminus \mathbb{F}^i_R\).
- \(\forall j < n\)
- \(\forall j = n\)
  - if \(x_j \in C_i, \delta^i(\overline{q_j^i}, 1) = q_{j+1}^i\),
  - if \(x_j \notin C_i, \delta^i(\overline{q_{j-1}^i}, 0) = \overline{q_{j+1}^i}\),
  - if \(x_j \notin C_i, \delta^i(q_j^i, 0) = q_{j+1}^i\),
  - if \(x_j \notin C_i, \delta^i(\overline{q_{j-1}^i}, 1) = \overline{q_{j+1}^i}\),
  - \(\forall j < n, \delta^i(q_j^i, 1) = q_{j+1}^i, \delta^i(q_j^i, 0) = q_{j+1}^i\).

The \(m\) DFAs are then assembled into a unique NFA by adding a single initial node \(q_I\) and allowing us to read a "1" from \(q_I\) to each initial node \(\overline{q_0^i}\). It is straightforward to see that the new automaton does not accept a string \(1w\), with \(w\) of length \(n\), if and only if \(w\) is the string writing of a valuation that satisfies all clauses. Indeed, in that case the different parses will all end in the rejecting states of each small automaton.

From this construction, a number of results concerning NFAs follow: for instance, the equivalence problem is \(\mathcal{NP}\)-hard.

As a further illustration, we represent the automaton used to encode the set of clauses \((x_1 \lor x_3)\), \((x_1 \lor \overline{x_3} \lor \overline{x_4})\), \((x_1 \lor \overline{x_2} \lor x_3 \lor x_4)\) in Figure 6.15.

In this case string 1100 is rejected, so the set of clauses is satisfiable.

### 6.5.3 A very long string

From the previous constructions it may seem that the fact that SAT instances can be encoded into NFAs helps us understand why the equivalence problem for NFAs is hard.

![](img/95878dcde648d53d16168218a2f181c3_150_0.png)

Fig. 6.15. An NFA that rejects strings satisfying clauses \((\overline{x_1} \lor \overline{x_3}), (x_1 \lor \overline{x_3} \lor \overline{x_4}), (x_1 \lor \overline{x_2} \lor x_3 \lor x_4)\).

![](img/95878dcde648d53d16168218a2f181c3_150_1.png)

Fig. 6.16. Automata for \((a^5)^*\) and \(\Sigma^* \setminus (a^5)^*\).

Since the equivalence problem is in itself linked to various inference problems, this is indeed alarming. But there is worse to come. We show now an automaton for which the smallest string **not** in the language is of exponential length with the size of the automaton. By doing this we illustrate why the equivalence problem for NFAs is not necessarily in \(\mathcal{NP}\). In the following we will only even require a one-symbol alphabet. We first note (Figure 6.16) how to build an automaton that recognises \((a^p)^*\) (Figure 6.16(a)), and \(\Sigma^* \setminus (a^p)^*\) (Figure 6.16(b)), for any value of \(p\) (and of particular interest are the prime numbers). We now extend this construction by taking for a set of
