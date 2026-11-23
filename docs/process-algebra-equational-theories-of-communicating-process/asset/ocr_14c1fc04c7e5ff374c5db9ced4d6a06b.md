basic axioms of the theory of parallel processes, and they cannot be derived from the other axioms. However, except for SC1, they can be derived for all closed terms. (If the counterparts of CM1, CM2, and CM4 are added to the theory as in the proof of Theorem 7.4.3, then also SC1 can be derived for closed terms.)

# **Theorem 7.4.4 (Standard concurrency)** For closed BCP(A, $\gamma$)-terms, the Axioms of Standard Concurrency SC2–7 are derivable from the other axioms of BCP(A, $\gamma$).

Proof The property for Axiom SC2 is proven by structural induction.

In view of Theorem 7.4.3 (Elimination), assume that p is a closed BSP(A)-term.

+   (i) Assume p == 0. Consequently, BCP(A, $\gamma$) $\vdash p || 1 = 0 || 1 = 1 || 0 + 0 || 1 = 0 + 0 = 0 = p$.

+   (ii) Assume p == 1. BCP(A, $\gamma$) $\vdash p || 1 = 1 || 1 + 1 || 1 + 1 || 1 = 0 + 0 + 1 = 1 = p$.

+   (iii) Assume p == a.q, for some a $\in$ A and closed BSP(A)-term q. It follows that BCP(A, $\gamma$) $\vdash p || 1 = a.q || 1 + 1 || a.q + a.q || 1 = a.(q || 1) + 0 + 0 = a.q = p$.

+   (iv) Assume p == p1 + p2, for some closed BSP(A)-terms p1 and p2. Then, BCP(A, $\gamma$) $\vdash p || 1 = p1 || 1 + p2 || 1 = p1 || 1 + p2 || 1 + 0 + p1 || 1 + p2 || 1 = p1 || 1 + p2 || 1 + 1 || p1 || 1 + 1 || p2 || 1 + p2 || 1 = p1 || 1 + p2 || 1 = p1 + p2 = p$.

The proof for Axiom SC3 is equally straightforward. Assume again that p is a closed BSP(A)-term.

+   (i) Assume p == 0. Consequently, BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = 1 || 0 + 1 || 1 + 0 = 1 = 1$.

+   (ii) Assume p == 1. BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = 1 || 1 + 1 || 1 = 1 + 1 = 1$.

+   (iii) Assume p == a.q, for some action a $\in$ A and closed BSP(A)-term q. BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = a.q || 1 + a.q || 1 + 1 || 1 = 0 + 1 = 1$.

+   (iv) Assume p == p1 + p2, for some closed BSP(A)-terms p1 and p2. It then follows that BCP(A, $\gamma$) $\vdash 1 || p + 1 || 1 = (p1 + p2) + 1 || p1 + 1 || p2 + 1 = 1 || p1 + 1 || 1 + p2 + 1 = 1 + 1 = 1$.

For the other four axioms, the theorem is proved simultaneously by natural induction on the total number of symbols in closed BCP(A, $\gamma$)-terms p, q, and r. Assume that this number of symbols is k. Based on Theorem 7.4.3 (Elimination), assume again that p, q, and r are BSP(A)-terms. The base case of the proof, where the number of symbols is three, and thus