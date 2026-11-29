[[T]]. This translation function is often called the Penn translation, after the group at the University of Pennsylvania that first studied it (Breazu-Tannen, Coquand, Gunter, and Scedrov, 1991).

```
[[x : T] ... = x
... = lambda x: [[T1]]. [[D2]]
... = [[D1]] [[D2]]
... = {1_r = [[D1]] ...}
... = [[D1]].1_j
... = [[C]] [[D]]
```

15.6.2 THEOREM: If D : Gamma | t : T, then [[T]] = [[D]] : [[T]], where [[T]] is the pointwise extension of the type translation to contexts: [[O]] = O and [[Gamma, x : T]] = [[Gamma]], x : [[T]].

Proof: Straightforward induction on D, using Lemma 15.6.1 for the T-Sub case.

Having defined these translations, we can drop the evaluation rules for the high-level language with subtyping, and instead evaluate terms by typechecking them (using the high-level typing and subtyping rules), translating their typing derivations to the low-level target language, and then using the evaluation relation of this language to obtain their operational behavior. This strategy is actually used in some high-performance implementations of languages with subtyping, such as the Yale compiler group's experimental Java compiler (League, Shao, and Trifonov, 1999; League, Trifonov, and Shao, 2001).

15.6.3 EXERCISE [*** -]: Modify the translations above to use simply typed lambda-calculus with tuples (instead of records) as a target language. Check that Theorem 15.6.2 still holds.

# Coherence

When we give a coercion semantics for a language with subtyping, there is a potential pitfall that we need to be careful to avoid. Suppose, for example,