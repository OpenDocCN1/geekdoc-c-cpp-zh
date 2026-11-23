# **Corollary 4.3.6 (Soundness)** Let s and t be MPT(A)-terms. If MPT(A) |- s = t, then P(MPT(A)) / <-> |- s = t.

# **Corollary 4.3.7 (Soundness)** Let p and q be two closed MPT(A)-terms. If MPT(A) |- p = q, then p<=>q.

This last corollary states that by using the process theory to reason about closed terms only bisimilar terms can be proved equivalent. Under the assumption that the model captures the appropriate intuitions about processes (such as, for example, operational intuitions concerning the execution of actions), this property guarantees that the equational theory for deriving equalities cannot lead to mistakes. The converse of this property, ground-completeness, assumes that the process theory is strong enough to derive all bisimilarities between closed terms. That is, assuming two closed MPT(A)-terms p and q that are bisimilar, it can be shown that p and q are also derivally equal, i.e., MPT(A) |- p = q. The idea behind the ground-completeness proof, given below, is to show MPT(A) |- p = q via the intermediate results MPT(A) |- p = p + q and MPT(A) |- p + q = q. Clearly, these intermediate results imply MPT(A) |- p = p + q = q. To understand the intuition behind this idea, recall the notion of summands as introduced in Exercise 4.2.3. The crucial idea of the ground-completeness proof is that, if p and q are bisimilar, it must be the case that every summand of p is a summand of q and vice versa. This implies that p as a whole can be seen as a summand of q and q as a whole as a summand of p, which corresponds to the above mentioned intermediate results.

The following two lemmas are needed in the ground-completeness proof.

# **Lemma 4.3.8 (Towards completeness)** Let p be a closed MPT(A)-term. If p -> p' for some closed term p' and a in A, then MPT(A) |- p = a.p' + p.

Proof The property is proven by induction on the structure of p.

+   (i) p == 0. This case cannot occur as 0 -/>.
+   (ii) p == b.p' for some b in A and closed term p'. The assumption that p -> p' implies that b == a and p' == p'. Thus, MPT(A) |- p = p + p = b.p' + p = a.p' + p.
+   (iii) p == p1 + p2 for some closed terms p1 and p2. From p -> p', it follows that p1 -> p' or p2 -> p'. By induction, (1) p1 -> p' implies MPT(A) |- p1 = a.p' + p1, and (2) p2 -> p' implies MPT(A) |- p2 = a.p' + p1. If p1 -> p', then MPT(A) |- p = p1 + p2 = (a.p' + p1) + p2 = a.p' + (p1 + p2) = a.p' + p. If p2 -> p', then