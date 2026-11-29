```
subtype^ac(A, S, T) = if (S, T) ∈ A, then true
else let A0 = A ∪ (S, T) in
if T = Top, then true
else if S = S1 × S2 and T = T1 × T2, then
subtype^ac(A0, S1, T1) and
subtype^ac(A0, S2, T2)
else if S = S1 → S2 and T = T1 → T2, then
subtype^ac(A0, S1, T1) and
subtype^ac(A0, S2, T2)
else if S = μX.S1, then
subtype^ac(A0, [X ← μX.S1]S1, T)
else if T = μX.T1, then
subtype^ac(A0, S, [X ← μX.T1]T1)
else false.
```

Figure 21-5: Amadio and Cardelli's subtyping algorithm

The exponential behavior of subtype^ac can be seen clearly in the following example. Define families of types Sn and Tn inductively as follows:

+   S0 = μX.Top × X
+   T0 = μX.Top × (Top × X)
+   Sn+1 = μX.X → Sn
+   Tn+1 = μX.X → Tn

Since Sn and Tn each contain just one occurrence of Sn-1 and Tn-1, respectively, their size (after expanding abbreviations) will be linear in n. Checking Sn <: Tn generates an exponential derivation, however, as can be seen by the following sequence of recursive calls

```
subtype^ac(∅, Sn, Tn)
= subtype^ac(A1, Sn → Sn-1, Tn → Tn)
= subtype^ac(A2, Sn → Sn-1, Tn-1 → Tn-1)
= subtype^ac(A3, Tn-1 and subtype^ac(A3, Sn-1, Tn-1)
= subtype^ac(A4, Tn → Tn-1, Sn → Sn-1) and ...
= subtype^ac(A6, Sn, Tn) and subtype^ac(A6, Tn-1, Sn-1) and ...
= etc.,
```

where

+   A1 = {(Sn, Tn)}
+   A2 = A1 ∪ {(Sn → Sn-1, Tn)}
+   A3 = A2 ∪ {(Sn → Sn-1, Tn → Tn-1)}
+   A4 = A2 ∪ {(Tn, Sn)}
+   A5 = A4 ∪ {(Tn → Tn-1, Sn)}
+   A6 = A5 ∪ {(Tn → Tn-1, Sn → Sn-1)}.