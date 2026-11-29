Perhaps surprisingly, this is the *only* situation where subsumption plays a crucial role in typing. In every other case where subsumption is used in a typing proof, the same statement can be proved by a different derivation in which subsumption is “postponed” by moving it down the tree toward the root. To see why this works, it is instructive to experiment a little with typing derivations involving subsumption, taking each typing rule in turn and thinking about how a derivation ending with this rule can be reorganized if one of its immediate subderivations ends with T-SUB.

For example, suppose we are given a typing derivation ending with T-ABS, whose immediate subderivation ends with T-SUB.

```
Γ, x:S1 |- S2 : S2   S2 <: T2
--------------------------- (T-SUB)
Γ, x:S1 |- S2 : T2
--------------------------- (T-ABS)
Γ |- λx:S1.S2 : S1 -> T2
```

Such a derivation can be rearranged so that subsumption is used *after* the abstraction rule to achieve the same conclusion:

```
Γ, x:S1 |- S2 : S2
--------------------------- (T-ABS)
Γ |- λx:S1.S2 : S1 -> S2   S1 <: S1   S2 <: T2
                                                (S-REFL) (T-ARROW)
                                                S1 -> S2 <: S1 -> T2
Γ |- λx:S1.S2 : S1 -> S2   S1 -> S2 <: S1 -> T2
----------------------------------------------- (T-SUB)
Γ |- λx:S1.S2 : S1 -> T2
```

A more interesting case is the application rule T-APP. Here there are two subderivations, either of which might end with T-SUB. Consider first the case where subsumption appears at the end of the left-hand subderivation.

```
Γ |- S1 : S11 -> S12   S11 -> S12 <: T11 -> T12
                                                (S-ARROW)
Γ |- S1 : T11 -> T12   (T-SUB)
Γ |- S2 : T11
------------------- (T-APP)
Γ |- S1 S2 : T12
```

From the results in the previous section, we may assume that the final rule in the derivation of S11 -> S12 <: T11 -> T12 is neither S-REFL nor S-TRANS. Given the form of its conclusion, this rule can then only be S-ARROW.