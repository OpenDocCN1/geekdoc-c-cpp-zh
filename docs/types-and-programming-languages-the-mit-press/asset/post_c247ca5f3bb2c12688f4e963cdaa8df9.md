
\(\mu F \in \mathcal{T}_f\) follows by the principle of induction from the fact that \(\mathcal{T}_f\) is \(F\)-closed. To obtain \(\mathcal{T}_f \subseteq \mu F\), we argue, by induction on the size of \(T\), that \(T \in \mathcal{T}_f\) implies \(T \in \mu F\). (The size of \(T \in \mathcal{T}_f\) can be defined as the length of the longest sequence \(\pi \in \{1, 2\}^*\) such that \(T(\pi)\) is defined.)

### 21.3.3 SOLUTION:
The pair \((\text{Top}, \text{Top} \times \text{Top})\) is not in \(\nu S\). To see this, just observe from the definition of \(S\) that this pair is not in \(S(X)\) for any \(X\). So there is no \(S\)-consistent set containing this pair, and in particular \(\nu S\) (which is \(S\)-consistent) does not contain it.

### 21.3.4 SOLUTION:
For an example of a pair of tree types that are related by \(\nu S\) but not by \(\mu S\), we can take the pair \((T, T)\) for any infinite type \(T\). Consider the set of pairs \(R = \{(T(\pi), T(\pi)) \mid \pi \in \{1, 2\}^*\}\). An examination of the definition of \(S\) easily gives \(R \subseteq S(R)\), and applying the principle of coinduction gives \(R \subseteq \nu S\). Then \((T, T) \in \nu S\) because \((T, T) \in R\). On the other hand, \((T, T) \notin \mu S\) because \(\mu S\) relates only finite types--this can be established by taking \(R'\) to be the set of all pairs of finite types and obtaining \(\mu S \subseteq R'\) by the principle of induction.

There are no pairs \((S, T)\) of finite types that are related by \(\nu S_f\), but not by \(\mu S_f\), because the two fixed points coincide. This follows from the fact that, for any \(S, T \in \mathcal{T}_f\), \((S, T) \in \nu S_f\) implies \((S, T) \in \mu S\). Since \(T\) is a finite tree, the latter statement follows, in turn, can be obtained by induction on \(T\). One needs to consider the cases of \(T\) being \(\text{Top}\), \(T_1 \times T_2\), \(T_1 \to T_2\), inspect the definition of \(S_f\), and use the equalities \(S_f(\nu S_f) = \nu S_f\) and \(S_f(\mu S_f) = \mu S_f\).

### 21.3.8 SOLUTION:
Begin by defining the identity relation on tree types: \(I = \{(T, T) \mid T \in \mathcal{T}\}\). If we can show that \(I\) is \(S\)-consistent, then the coinduction principle will tell us that \(I \subseteq \nu S\)--that is, \(\nu S\) is reflexive. To show the \(S\)-consistency of \(I\), consider an element \((T, T) \in I\), and proceed by cases on the form of \(T\). First, suppose \(T = \text{Top}\). Then \((T, T) = (\text{Top}, \text{Top})\), which is in \(S(I)\) by definition. Suppose, next, that \(T = T_1 \times T_2\). Then, since \((T_1, T_1), (T_2, T_2) \in I\), the definition of \(S\) gives \((T_1 \times T_2, T_1 \times T_2) \in S(I)\). Similarly for \(T = T_1 \to T_2\).

### 21.4.2 SOLUTION:
By the coinduction principle, it is enough to show that \(U \times U\) is \(F^{TR}\)-consistent, i.e., \(U \times U \in F^{TR}(U \times U)\). Suppose \((x, y) \in U \times U\). Pick any \(z \in U\). Then \((x, z), (z, y) \in U \times U\), and so, by the definition of \(F^{TR}\), also \((x, y) \in F^{TR}(U \times U)\).

### 21.5.2 SOLUTION:
To check each invertibility, we just inspect the definitions of \(S_f\) and \(S\) and make sure that each set \(G_{(S,T)}\) contains at most one element.

In the definitions of \(S_f\) and \(S\) each clause explicitly specifies the form of a supportable element and the contents of its support set, so writing down \(support_{s_i}\) and \(support_{t_i}\) is easy. (Compare with the support function for \(S_m\) in Definition 21.8.4)

### 21.5.4 SOLUTION:
$$ \frac{i}{h} \frac{a}{a} \frac{b}{c} \frac{c}{d} \frac{d}{e} \frac{e}{b} \frac{f}{c} \frac{g}{f} \frac{g}{g} \frac{-}{g} $$

### 21.5.6 SOLUTION:
No, an \(x \in \nu F \setminus \mu F\) does not have to lead to a cycle in the support graph: it can also lead to an infinite chain. For example, consider \(F \in \mathcal{P}(\mathbb{N}) \to \mathcal{P}(\mathbb{N})\) defined by \(F(X) = \{0\} \cup \{n \mid n+1 \in X\}\). Then \(\mu F = \{0\}\) and \(\nu F = \mathbb{N}\). Also, for any \(y \in \nu F \setminus \mu F\), that is for any \(n > 0\), \(support(n) = \{n+1\}\), generating an infinite chain.

### 21.5.13 SOLUTION:
First, consider partial correctness. The proof for each part proceeds by induction on the recursive structure of a run of the algorithm:

- 1. From the definition of lfp, it is easy to see that there are two cases where lfp(X) can return true. If lfp(X) = true because \(X = \emptyset\), we have \(X \in \mu F\) trivially. On the other hand, if lfp(X) = true because lfp(support(X)) = true, then, by the induction hypothesis, \(support(X) \subseteq \mu F\), from which Lemma 21.5.8 yields \(X \in \mu F\).
- 2. If lfp(X) = false because \(support(X) \uparrow\), then \(X \notin \mu F\) by Lemma 21.5.8. Otherwise, lfp(X) = false because lfp(support(X)) = false, and, by the induction hypothesis, \(support(X) \not\subseteq \mu F\). By Lemma 21.5.8, \(X \notin \mu F\).

Next, we want to characterize the generating functions \(F\) for which lfp is guaranteed to terminate on all finite inputs. For this, some new terminology is helpful. Given a finite-state generating function \(F \in \mathcal{P}(\mathcal{U}) \to \mathcal{P}(\mathcal{U})\), the partial function \(\mathit{height}_F \in \mathcal{U} \to \mathbb{N}\) (or just \(\mathit{height}\)) is the least partial function satisfying the following condition:^2

$$ \mathit{height}(x) = \begin{cases} 0 & \text{if } support(x) = \emptyset \\ 0 & \text{if } support(x) \uparrow \\ 1 + \max\{\mathit{height}(y) \mid y \in support(x)\} & \text{if } support(x) \neq \emptyset \end{cases} $$

(Note that \(\mathit{height}(x)\) is undefined if \(x\) either participates in a reachability cycle itself or depends on an element from a cycle.) A generating function \(F\) is said to be finite height if \(\mathit{height}_F\) is a total function. It is easy to check that, if \(y \in support(x)\) and both \(\mathit{height}(x)\) and \(\mathit{height}(y)\) are defined, then \(\mathit{height}(y) < \mathit{height}(x)\).

2. Observe that this way of phrasing the definition of height can easily be rephrased as the least fixed point of a monotone function on relations representing partial functions.

Now, if \(F\) is finite state and finite height, then lfp(X) terminates for any finite input set \(X \subseteq \mathcal{U}\). To see this, observe that, since \(F\) is finite state, for every recursive call lfp(Y) descended from the original call lfp(X), the set \(Y\) is finite. Since \(F\) is finite height, \(h(Y) = \max\{\mathit{height}(y) \mid y \in Y\}\) is well defined. Since \(h(Y)\) decreases with each recursive call and is always non-negative, it serves as a termination measure for lfp.

### 21.8.5 SOLUTION:
The definition of \(S_d\) is the same as that of \(S_m\), except that the last clause does not contain the conditions \(T \neq \mu X.T_1\) and \(T \neq \text{Top}\). To see that \(S_d\) is not invertible, observe that the set \(G(\mu X.\mu Y.\text{Top})\) contains two generating sets, \(\{(\text{Top}, \mu Y.\text{Top})\}\) and \(\{(\mu X.\text{Top}, \text{Top})\}\). (Compare the contents of this set for the function \(S_m\).)

Because all the clauses of \(S_d\) and \(S_m\) are the same, except the last, and the last clause of \(S_m\) is a restriction of the last clause of \(S_d\), the inclusion \(\nu_{S_m} \subseteq \nu_{S_d}\) is obvious. The other inclusion, \(\nu_{S_d} \subseteq \nu_{S_m}\), can be proved using the principle of coinduction together with the following lemma, which establishes that \(\nu_{S_d}\) is \(S_m\)-consistent.

### A.17 LEMMA:
For any two \(\mu\)-types \(S, T\), if \((S, T) \in \nu_{S_d}\), then \((S, T) \in \nu_{S_m}(\nu_{S_d})\).

Proof sketch: By lexicographic induction on \((n, k)\), where \(k = \mu\text{-height}(S)\) and \(n = \mu\text{-height}(T)\). This induction verifies the informal idea that any derivation of \((S, T) \in \nu_{S_d}\) can be transformed into another derivation of the same fact, that also happens to be a derivation of \((S, T) \in \nu_{S_m}\). The restrictions in the rule of left \(\mu\)-folding dictate that the transformed derivation has the property that every sequence of applications of \(\mu\)-folding rules starts with a sequence of left \(\mu\)-foldings, which are then followed by a sequence of right \(\mu\)-foldings.

### 21.9.2 SOLUTION:
```
T ⊢ T       S ⊢ T1       S ⊢ T2
---------   ------------   ------------
S ⊢ T1 × T2 S ⊢ T1 × T2  S ⊢ T1 × T2

S ⊢ T1      S ⊢ T2       S ⊢ [X ↦ μX.T]T
---------   ------------   -------------
S ⊢ T1 → T2 S ⊢ T1 → T2  S ⊢ μX.T
```

(Note, as a point of interest, that the generating function \(TD\) differs from the generating functions we have considered throughout this chapter: it is not invertible. For example, \(B \in A \times B \times C\) is supported by the two sets \(\{B \in A \times B\}\) and \(\{B \in B \times C\}\), neither of which is a subset of the other.)

### 21.9.7 SOLUTION:
All the rules for \(BU\) are the same as the rules for \(TD\) given in the solution of Exercise 21.9.2, except the rule for types starting with a \(\mu\) binder:

```
S ≤ T
-----
[X ↦ μX.T]S ≤ μX.T
```
