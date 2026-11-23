```
BCP(A, \gamma) \vdash (p || q) r
= (p || q) || r + r || (p || q) + (p || q) || r
= (p || q || q || p || q) || r + r || (p || q) + r || (p || q)
= (p || q) || r + q || (p || p) || r + r || (p || q) + r || (p || q)
+ r || (p || q) + r || (q || p) + r || (p || q)
= p || (q || r) + q || ((p || r) + p || (q || r)) + r || (q || p)
+ (r || p) || q + r || (q || p) + p || (q || r)
= p || (q || r) + q || ((r || p) + p || (q || r)) + r || (q || p)
+ (r || p) || q + r || (q || p) + p || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r) + (q || r) || p
+ r || (p || q) || q + r || (p || p) || p + r || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r) + (q || r) || p
+ r || (p || q) || q + r || (q || p) || p + p || (q || r)
= p || (q || r) + (q || r) || p + p || (q || r)
= p || (q || r).
```

Induction then proves the theorem for SC4-7 for all closed BCP(A, \gamma)-terms. □

Because of Axiom SC4, it is not necessary to write parentheses in expressions like x || y || z. Therefore, a notation for generalized parallel composition is introduced, similar to Notation 5.5.19 (Generalized choice). Considering Axiom SC2, the parallel composition of an empty set of process terms results in the empty process.

# **Notation 7.4.5 (Generalized merge)**

Let I \subset N be some finite index set of natural numbers, j \in N \\ I a fresh index not in I, and t_i, for all i \in I \cup {j}, arbitrary terms in some process theory containing the merge operator ||.

```
||_{i \in \emptyset} t_i \equiv 1 and ||_{i \in I \cup \{j\}} t_i \equiv t_j ||_{i \in I} t_i.
```

Similarly, based on Axiom SC5, a generalized notation for the communication merge can be introduced, where it is important to observe that the communication merge does not have an identity element (which implies that the notation cannot be defined for an empty index set).

# **Notation 7.4.6 (Generalized communication merge)**

Let I \subset N be some finite, non-empty index set of natural numbers, j \in N \\ I a fresh index not in I, and t_i, for all i \in I \cup {j}, arbitrary terms in some process theory containing the communication merge operator |.

```
|_{i \in \{j\}} t_i \equiv t_j and |_{i \in I \cup \{j\}} t_i \equiv t_j |_{i \in I} t_i.
```

Using these notations, the following expansion theorem can be formulated.