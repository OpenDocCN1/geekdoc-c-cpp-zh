closed terms of type T. We will specify these sets using a relation R and write R T t when t is in R_T. (The sets R_T are sometimes called saturated sets or reducibility candidates.)

Here is the definition of R for the base language:

+   - R bool t iff t is a closed term of type bool and t halts in a value
+   - R (T1 -> T2) t iff t is a closed term of type T1 -> T2 and t halts in a value and for any term s such that R T1 s, we have R T2 (t s).

This definition gives us the strengthened induction hypothesis we need. Our primary goal is to show that all programs — i.e., all closed terms of base type — halt. But closed terms of base type can contain subterms of functional type, so we need to know something about these as well. Moreover, it is not enough to know that these subterms halt, because the application of a normalized function to a normalized argument involves a substitution, which may enable more reduction steps. So we need a stronger condition for terms of functional type: not only should they halt themselves, but, when applied to halting arguments, they should yield halting results.

The form of R is characteristic of the logical relations proof technique. (Since we are just dealing with unary relations here, we could perhaps more properly say logical properties.) If we want to prove some property P of all closed terms of type A, we proceed by proving, by induction on types, that all terms of type A possess property P, all terms of type A -> A preserve property P, all terms of type (A -> A) -> (A -> A) preserve the property of preserving property P, and so on. We do this by defining a family of properties, indexed by types. For the base type A, the property is just P. For functional types, it says that the function should map values satisfying the property at the input type to values satisfying the property at the output type.

When we come to formalize the definition of R in Coq, we hit a problem. The most obvious formulation would be as a parameterized Inductive proposition like this:

```
Inductive R : ty -> tm -> Prop :=
| R_bool : b t, has_type empty t Bool ->
halts t ->
R Bool t
| R_arrow : T1 T2 t, has_type empty t (Arrow T1 T2) ->
halts t ->
(s, R T1 s -> R T2 (app t s)) ->
R (Arrow T1 T2) t.
```

Unfortunately, Coq rejects this definition because it violates the strict positivity requirement for inductive definitions, which says that the type being defined must not occur to the left of an arrow in the type of a constructor argument. Here, it is the third argument to R_arrow, namely ( s, R T1 s -> R T2 (app t s) ), and specifically the R T1 s part, that violates this rule. (The outermost arrows separating the constructor arguments don't count when applying this rule; otherwise we could never have genuinely inductive properties at all!) The reason for the rule is that types defined with non-positive recursion can be used to build non-terminating functions, which as we know would be a disaster for Coq's logical soundness. Even though the relation we want in this case might be perfectly innocent, Coq still rejects it because it fails the positivity test.