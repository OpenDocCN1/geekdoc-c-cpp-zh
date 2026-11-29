looking at the left-hand side we would not be able to see that they were still accessible.

+   5. Justify these refinements to the definition of evaluation by showing that they do not affect final results, except for introducing the possibility of memory exhaustion:

+   (a) If t | μ --ge*--> t' | μ', then t | μ -*--> t' | μ', for some μ' such that μ' has a larger domain than μ'' and the two coincide where both are defined.

+   (b) If t | μ -*--> t' | μ', then either

+   i. t | μ --ge*--> t | μ'', for some μ'' such that μ'' has a smaller domain than μ' and coincides with μ' where μ' is defined, or else

+   ii. evaluation of t | μ runs out of memory--i.e., reaches a state t''' | μ''', where the next step of evaluating t''' needs to allocate a fresh location, but none is available because reachable(t''', μ''') = L.

This simple treatment of garbage collection ignores several aspects of real stores, such as the fact that storing different kinds of values typically requires different amounts of memory, as well as some more advanced language features, such as finalizers (pieces of code that will be executed when the run-time system is just about to garbage collect a data structure to which they are attached) and weak pointers (pointers that are not counted as "real references" to a data structure, so that the structure may be garbage collected even though weak pointers to it still exist). A more sophisticated treatment of garbage collection in operational semantics can be found in Morrisett et al. (1995).

# 13.4.1 SOLUTION:

```
let r1 = ref (λx:Nat.0) in
let r2 = ref (λx:Nat.(!r1)x) in
(r1 := (λx:Nat.(!r2)x);
r2);
```

# 13.5.2 SOLUTION: Let μ be a store with a single location l

```
μ = (l ↦ λx:Unit. (!l)(x)),
```

and Γ the empty context. Then μ is well typed with respect to both of the following store typings:

```
Σ1 = l:Unit→Unit
Σ2 = l:Unit→(Unit→Unit).
```