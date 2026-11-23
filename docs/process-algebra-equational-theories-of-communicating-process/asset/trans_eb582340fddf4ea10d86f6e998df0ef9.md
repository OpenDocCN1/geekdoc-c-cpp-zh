

a closed BCP(A, \(\gamma\))-term is deadlock free if and only if it is derivably equal to a closed BSP(A)-term without 0 occurrence. Show that \(\partial_{\eta}((c.a.1 + c.b.1) || b.1)\) does have a deadlock. This again illustrates the difference between terms like c.a.1 + c.b.1 and c.(a.1 + b.1).

- 7.4.3 Prove that BCP(A, \(\gamma\)) \(\vdash x || y = y || x\).

- 7.4.4 Prove that, for each atomic action \(a \in A\) and natural numbers \(m, n \in \mathbf{N}\), BCP(A, \(\gamma\)) \(\vdash a^{m+1} || a^{n+1} = a^{m+n+1}\), where \(a^k\) for any \(k \in \mathbf{N}\) is the k-fold action prefix of Notation 4.6.6.

- 7.4.5 Prove Proposition 7.4.2 (Communication with the empty process).

- 7.4.6 Complete the proof of Theorem 7.4.3 (Elimination).

- 7.4.7 Prove Proposition 7.4.8 (Free-Merge Axiom).

- 7.4.8 Prove that the following identities follow from (BCP + FMA)(A, \(\emptyset\)), for arbitrary terms x, y, and z:
  - (a) \((x || y) || z = 0\);
  - (b) if x = x + 1 and y = y + 1, then x || y = 1;
  - (c) if x = x || 1 or y = y || 1, then x || y = 0;
  - (d) 1 || x = 1 | x + 1 | x || y.

- 7.4.9 In (BCP + FMA)(A, \(\emptyset\)), prove the following identities for all closed terms p and q, and action a.
  - (a) \(a.p || q = 0\);
  - (b) \(1 || p = 1 || p || p\);
  - (c) \(p + p || q = p\);
  - (d) \(p || p || q = p || q\);
  - (e) \(p + p || (1 || q) + p || 0 = p + p || 0\).

- 7.4.10 Write out the proofs of Theorems 7.4.9 (Expansion theorem for free merge) and 7.4.10 (Expansion theorem for handshaking communication) in full detail.

- 7.4.11 Consider Theorem 7.4.3 (Elimination). Argue that the elimination of parallelism operators from a closed BCP(A, \(\gamma\))-term may result in a BSP(A)-term with a length that is exponential in the number of symbols of the original term. Write a computer program that implements the rewriting system used in the proof of Theorem 7.4.3. Use this program to eliminate the parallelism operators from term \(a^3 || b^3 || c^3 || c^1\), where \(d^n\) for action d and natural number n is the n-fold action prefix of Notation 4.6.6. For simplicity, assume there is no communication (take \(\gamma = \emptyset\)).

- 7.4.12 Give an axiomatization of the theory BCP(A, \(\emptyset\)) without communication-merge operator, where the termination behavior is coded into the left-merge operator.

## 7.5 The term model

In the previous section, the process theory BCP(A, \(\gamma\)), with A a set of actions and \(\gamma\) a communication function on A, has been introduced. This section considers a model of this equational theory, using a set of operational rules as in the earlier chapters. The basis is the term algebra P(BCP(A, \(\gamma\))) = (C(BCP(A, \(\gamma\))), +, ||, |, |_|, (a...)_{a∈A}, (\(\delta_H\))_{H⊆A}, 0, 1).

The term deduction system for BCP(A, \(\gamma\)) is obtained by extending the term deduction system for (BSP + DH)(A) with deduction rules for the parallelism operators merge, left merge, communication merge, and is given in Table 7.4. The rules for the parallelism operators were already informally introduced in Section 7.2. The rules for left merge and communication merge each show a different part of the behavior of the merge operator.

TDS(BCP(A, \(\gamma\))):
TDS((BSP + DH)(A)):
binary: || -- |_| -- | -:

| 前提 | 结论 |
|------|------|
| x → x′, y → y′ | x ∥ y → x′ ∥ y′ |
| x → x′, y → y′ | x |_| y → x′ |_| y |
| a → x′, b → y′, γ(a,b) = c | x | y → x′ | y′ |
| y → y′, x → x′ | x | y → x′ | y′ |
| x → x′, y → y′ | x |_| y → x′ |_| y′ |
| x → x′, y → y′ | x | y → x′ | y′ |

Table 7.4. Term deduction system for BCP(A, \(\gamma\)) (with a, b, c ∈ A).

Given the equational theory and the term deduction system, the development goes along the same lines as earlier. Conservativity, and completeness results goes along the same lines as earlier. Figure 7.2 visualizes the conservativity results, introducing the Minimal Theory of Communicating Processes, MTCP (see Exercise 7.5.9).

### Proposition 7.5.1 (Congruence) Bisimilarity is a congruence on term algebra P(BCP(A, \(\gamma\))).

Proof The result follows immediately from the format of the deduction rules in Tables 4.2, 4.4, 6.10, and 7.4, and Theorem 3.2.7 (Congruence theorem).

### Definition 7.5.2 (Term model of BCP(A, \(\gamma\))) The term model of BCP(A, \(\gamma\)) is the quotient algebra P(BCP(A, \(\gamma\)))/≡_Δ.

### Theorem 7.5.3 (Soundness) Theory BCP(A, \(\gamma\)) is a sound axiomatization of the algebra P(BCP(A, \(\gamma\)))/≡_Δ, i.e., P(BCP(A, \(\gamma\)))/≡_Δ ⊨ BCP(A, \(\gamma\)).

Proof Exercise 7.5.6.

### Theorem 7.5.4 (Conservative ground-extension) Process theory BCP(A, \(\gamma\)) is a conservative ground-extension of process theory BSP(A).

Proof Exercise 7.5.7.

### Theorem 7.5.5 (Ground-completeness) The process theory BCP(A, \(\gamma\)) is a ground-complete axiomatization of the term model P(BCP(A, \(\gamma\)))/≡_Δ, i.e., for any two closed BCP(A, \(\gamma\))-terms p and q, P(BCP(A, \(\gamma\)))/≡_Δ ⊨ p = q implies BCP(A, \(\gamma\)) \(\vdash\) p = q.

Proof Exercise 7.5.8.

![](img/619ff34883e27f18a1edbc94b2635249_234_0.png)

Fig. 7.2. Conservativity results for BCP(A, \(\gamma\)).

### Exercises

- 7.5.1 Draw the transition system of the following BCP(A, \(\gamma\))-terms, using the operational rules of Tables 4.2, 4.4, 6.10 and 7.4. Assume that a(a, b) = c is the only defined communication and that H = {a, b}.
  - (a) a.a.1 || b.b.1;
  - (b) ∂_H(a.a.1 || b.b.1);
  - (c) a.1 + b.1 || (a.1 + b.1);
  - (d) δ_R((a.1 + b.1) || (a.1 + b.1));
  - (e) a.a.1 || a.a.1.

- 7.5.2 Use the definition of bisimilarity and the operational rules of the term deduction system of BCP(A, \(\gamma\)) to show that a.1 || p ≈ a.p, for any action a ∈ A and closed BCP(A, \(\gamma\))-term p.

- 7.5.3 Let x, y, and z be arbitrary process terms. Give an example to show that equation (x + y) || z = x || z + y || z is not valid in P(BCP(A, \(\gamma\))) / ≈. Note that the communication function is assumed to be empty, i.e., communication is not allowed.

- 7.5.4 Let x and y be process terms. Give an example to show that δ_H(x || y) = δ_H(x) || δ_H(y) is not valid in P(BCP(A, \(\gamma\))) / ≈. Is this equation valid if γ = ∅?

- 7.5.5 Define the n-fold parallel-composition operator ||^n in the process theory BCP(A, \(\emptyset\)), with n ∈ N, inductively as follows:
  - x^{||0} = 1 and, for all n ∈ N,
  - x^{||(n+1)} = x^{||n} || x.
  Prove that for any action a ∈ A, BCP(A, \(\emptyset\)) \(\vdash\) (a.1)^{||n} = a^n1, for all n ∈ N, with a^n the n-fold action prefix of Notation 4.6.6. Show that BCP(A, \(\emptyset\)) / ≈ (a.b.1)^{||n} = a^n b^n 1.

- 7.5.6 Prove Theorem 7.5.3 (Soundness of BCP(A, \(\gamma\))).

- 7.5.7 Prove Theorem 7.5.4 (Conservative ground-extension).

- 7.5.8 Prove Theorem 7.5.5 (Ground-completeness of BCP(A, \(\gamma\))).

- 7.5.9 Develop the process theory MTCP(A, \(\gamma\)). That is, define the equational theory, prove an elimination and a conservativity result, and give a term model proving both soundness and ground-completeness. Also, prove that theory BCP(A, \(\gamma\)) is a conservative ground-extension of MTCP(A, \(\gamma\)).

## 7.6 Recursion, buffers, and bags

The fact that all occurrences of the parallel-composition operators can be eliminated from each closed BCP(A, \(\gamma\))-term does not imply that the addition of parallel composition is without consequences in a context with recursion. In fact, using parallel composition (even without communication), it is possible to give a finite guarded recursive specification over the signature of the theory BCP(A, \(\gamma\)) of a process that is not finitely definable over any of the earlier theories.

To extend BCP(A, \(\gamma\)) with recursion, the theory is extended with constants \(\mu X. E\) for any recursion variable X in a recursive specification E, and with axioms corresponding to the equations in all the recursive specifications of interest. The resulting theory is theory BCP_rec(A, \(\gamma\)). The term deduction system TDS(BCP_rec(A, \(\gamma\))) is obtained by merging the term deduction systems TDS(BSP_rec(A)) of Table 5.2 and TDS(BCP(A, \(\gamma\))) of Table 7.4. The resulting term model is P(BCP_rec(A, \(\gamma\)))/≈. There are no elimination and groundedness results, but the extension with recursion is conservative.

Recursion principles are needed to allow meaningful equational reasoning in a context with recursion. The development goes along the lines of Section 6.6, which discusses the extension of TSP(A) with recursion. The extension of BCP(A, \(\gamma\)) and BCP_rec(A, \(\gamma\)) with projection, needed for AIP and AIP-, is straightforward. Definition 5.5.8 (Guardedness) carries over to the current context. The reasoning leading to Theorem 7.6.2 (Recursion principles) uses the following generalization of Proposition 5.5.26 (HNF property), which shows that every guarded (BCP + PR)_rec(A, \(\gamma\))-term can be rewritten into a head normal form (see Definition 5.5.24).

### Proposition 7.6.1 (HNF property) Process theory (BCP + PR)_rec(A, \(\gamma\)) satisfies the HNF property.

**Proof** It needs to be shown that every guarded (BCP + PR)_rec(A, \(\gamma\))-term can be rewritten into a head normal form. It may be assumed that this term, say s, is completely guarded. The proof is by induction on the structure of s. Compared to Proposition 5.5.26, there are four extra cases to consider:

- s ≡ ∂_H(s'), for some completely guarded (BCP + PR)_rec(A, \(\gamma\))-term s' and subset of actions H ⊆ A;
- s ≡ s' || s'', for completely guarded (BCP + PR)_rec(A, \(\gamma\))-terms s' and s'';
- s ≡ s'[s''], for completely guarded (BCP + PR)_rec(A, \(\gamma\))-terms s' and s'';
- s ≡ s' || s'', for completely guarded (BCP + PR)_rec(A, \(\gamma\))-terms s' and s''.

These cases are not difficult. See Exercise 7.6.1.

### Theorem 7.6.2 (Recursion principles) The principles RDP, RDP-, RSP, and AIP- are valid in the model P((BCP + PR)_rec(A, \(\gamma\)))/≈. Principle AIP is not valid in this model. RDP, RDP-, and RSP are also valid in model P(BCP_rec(A, \(\gamma\)))/≈.

