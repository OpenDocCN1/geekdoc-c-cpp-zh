**Definition 10.7.2** A class of grammars is **polynomially identifiable** in the limit with probability one with queries from QUER if_def there exists an algorithm **A** and a polynomial p() for which VG in G, **A** identifies G in the limit with probability one, and, for any valid run p with n queries, we have

∀ i ≤ n + 1, RT(p, i) ≤ p(||G||, LQ(p, i)).

Let p be a run of a learner **A**. Let (r1, r2, ... rm) be the sequence of **replies** to queries (Q1, Q2, ..., Qm) the Oracle makes during run p. We will say that **A** is **polynomially bounded t_def** if there exists a polynomial p(.), which, with probability one, when given any target grammar G, any run p, at any query point k of the run, denoting the runtime up to that point by tk, we have:

+   - |Qk| ≤ p(||G||, max{|ri| : i < k}),
+   - tk ∈ O(p(||G||, max{|ri| : i < k})).

# ## 10.7.1 Extended membership queries

An extended membership query is made by providing to the Oracle a string x. The Oracle then has to return the probability of x.

It is easy to show that DFPAs are learnable from extended membership queries only if DFAs are learnable from membership queries, which is known not to be the case as shown in Section 9.2.

# **Theorem 10.7.1** DPFA(Σ) is not identifiable in the limit with probability one by a polynomially bounded learner from extended membership queries only.

**Proof.** If not, DFA(Σ) would be identifiable from membership queries. We transform a completed DFA A = (Q, Σ, δ, q0, F) into a DPFA B = (Q', Σ', δ', q0', FP) as follows:

+   - Q' = Q ∪ {qf};
+   - Σ' = Σ ∪ {'+', '-'};
+   - ∀ q ∈ Q, δ'(q, '+') = qf, δ'(q, '-') = qf.
+   - ∀ q ∈ Q, Σ, δ(q, a) = δ(q, a);
+   - qf = qa;
+   - ∀ q ∈ Q, FP(q) = 0, FP(qf) = 1;
+   - ∀ q ∈ Q, va ∈ Σ, FP(q, a) = ...;
+   - if q ∈ F then FP(q, '+') = 1/3, FP(q, '-') = 0,
+   - if q ∉ F then FP(q, '+') = 0, FP(q, '-') = 1/2.

The above construction is made from a completed DFA, i.e. a DFA to which eventually an extra non-final state has been added and is reached by all absent transitions. This ensures that through the construction we have w ∈ LA <=> Pr_B(w(+)) = (2-|Σ|)^-|w|. An extended membership query therefore gives us the same information on the underlying DPFA as a membership query would.