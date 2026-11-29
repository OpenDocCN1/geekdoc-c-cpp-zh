zero belongs to B, the topology U is also Hausdorff. From the definition of B it is clear that U is the largest among locally convex topologies S in X for which all inclusions

    i_α : (X_α, T ↾ X_α) → (X, S)

are continuous. Thus U = T_A by property (2). □

The topology T_A defined in Theorem 3.6.1 is called the internal injective limit of the topologies T ↾ X_α; see [27, Section 6.3]. The customary notation is

    T_A = inj lim_{α∈A}(T ↾ X_α)    and    (X, T_A) = inj lim_{α∈A}(X_α, T ↾ X_α).

Families A and B of sets are called interlacing if each A ∈ A is contained in some B ∈ B, and each B ∈ B is contained in some A ∈ A.

**Proposition 3.6.2.** *Let (X, T) be a locally convex space, and let A = {X_α : α ∈ A} and B = {X_β : β ∈ B} be interlacing families of subspaces of X. If A is directed and X = ⋃_{α∈A} X_α, then B is directed, X = ⋃_{β∈B} X_β, and

    inj lim_{α∈A}(T ↾ X_α) = inj lim_{β∈B}(T ↾ X_β).*

PROOF. Let T_A = inj lim_{α∈A}(T ↾ X_α) and T_B = inj lim_{β∈B}(T ↾ X_β). Choose α ∈ A and find β ∈ B with X_α ⊂ X_β. The diagram

```
(X_α, T↾X_α) --i_α--> (X, T_B)
      |                       |
      |                       |
      v                       v
(X_β, T↾X_β) --id--> (X_β, T_B↾X_β)
```

commutes, and the vertical maps are clearly continuous. By Theorem 2.6.1, condition (i), the map id is continuous as well. Thus the map i_α is continuous, and we conclude from Theorem 2.6.1, condition (ii), that id : (X, T_A) → (X, T_B) is continuous. The proposition follows by symmetry. □

A sequence {x_k} in a topological linear space X is called Cauchy if for each neighborhood U of zero, x_k ∈ U for all but finitely many k. If each Cauchy sequence in X converges, the space X is called sequentially complete. A closed subspace of a sequentially complete space is sequentially complete.

**Theorem 3.6.3.** *Let (X, T) be a locally convex space, and let J = {X_j : j ∈ N} be an increasing sequence of closed subspaces of X such that X = ⋃_{j∈N} X_j. Then

    (X, S) = inj lim_{j→∞}(X_j, T ↾ X_j)

has the following properties:*

+   (1) A sequence {x_n} in X converges in (X, S) if and only if {x_n} is a sequence in some X_j that converges in (X_j, T).
+   (2) E ⊂ X is S bounded if and only if E is a T bounded subset of some X_j.
+   (3) If each (X_j, T ↾ X_j) is sequential, then a linear map φ from (X, S) to a locally convex space Y is continuous whenever lim φ(x_n) = 0 for each sequence {x_n} that converges to zero in (X, S).
+   (4) If each (X_j, T ↾ X_j) is sequentially complete, then so is (X, S).