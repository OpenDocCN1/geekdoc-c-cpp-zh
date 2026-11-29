can promote the type of the argument to match the domain of the function, or we can promote the type of the function (by demoting its argument type) so that it expects an argument of the type we actually plan to give it—but we cannot get rid of the substitution altogether. This observation corresponds precisely with our intuition that this gap-bridging use of substitution is essential to the power of the system.

Another case we have to consider is where the last rule in a derivation is subsumption and its immediate subderivation also ends with subsumption. In this case, the two adjacent uses of subsumption can be coalesced into one—i.e., any derivation of the form

```
... ...
Γ ⊢ s : S   S <: U
------------------ (T-SUB)
Γ ⊢ s : U   U <: T
------------------ (T-SUB)
Γ ⊢ s : T
```

can be rewritten:

```
... ...
Γ ⊢ s : S   S <: U   U <: T
--------------------------- (S-TRANS)
Γ ⊢ s : S   S <: T
--------------------------- (T-SUB)
Γ ⊢ s : T
```

# 16.2.1 Exercise [* ->]. To finish the experiment, show how to perform similar rearrangements on derivations in which T-SUB is used before T-RCD or T-PROJ. □

By applying these transformations repeatedly, we can rewrite an arbitrary typing derivation into a special form where T-SUB appears in only two places: at the end of right-hand subderivations of applications, and at the very end of the whole derivation. Moreover, if we simply delete the one at the very end, no great harm will result: we will still have a derivation assigning a type to the same term—the only difference is that the type assigned to this term may be a smaller (i.e., better) one. This leaves just one place, applications, where uses of subsumption can still occur. To deal with this case, we can replace the application rule by a slightly more powerful one

```
Γ ⊢ t1 : T11 -> T12   Γ ⊢ t2 : T11   T2 <: T11
-----------------------------------------------
Γ ⊢ t1 t2 : T12
```

incorporating a single instance of subsumption as a premise. Every subderivation of the form application-preceded-by-subsumption can be replaced by a use of this rule, which leaves us with no uses of T-SUB at all. Moreover, the enriched application rule is syntax directed: the shape of the term in the conclusion prevents it from overlapping with the other rules.