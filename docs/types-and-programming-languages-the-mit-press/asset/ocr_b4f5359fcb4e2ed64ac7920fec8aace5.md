```
Case T-TAPP: t = t1 [T2] |- t1 : ∀X:K11.T12 |- T2 :: K11
```

By the induction hypothesis, either t1 is a value or else it can make a step of evaluation. If t1 can take a step, then rule E-TAPP applies to t. If t1 is a value, then the canonical forms lemma (30.3.15) tells us that t1 is a type abstraction, so rule E-TAPPTAPS applies to t.

30.3.17 EXERCISE [RECOMMENDED, **, **]: Suppose we add to the type equivalence relation the following peculiar rule:

```
T--T ≡ ∀X:*. T
```

Which, if any, of the basic properties of the system would fail? On the other hand, suppose that we add this rule:

```
S--T = T--S
```

Now which properties fail, if any?

# Kinding

In the definition of F_omega in Figure 30-1 we took some pains to ensure the well-kindedness of the types we can derive for terms using the rules. In particular, T-As checks that the type annotation on a lambda-abstraction is well formed before adding it to the context, and T-Eq checks that the type T being attributed to t has kind *. The precise sense in which these checks ensure well-formedness is given by the following proposition.

30.3.18 DEFINITION: A context Γ is said to be well formed if (1) Γ is empty, or (2) Γ = Γ1, x:T with Γ1 well formed and Γ ⊢ T :: *, or (3) Γ = Γ1, X:K with Γ1 well formed.

30.3.19 PROPOSITION: If Γ ⊢ t : T and Γ is well formed, then Γ ⊢ T :: *.

Proof: Routine induction, using Lemma 30.3.4(1) for the T-TAPP case.

# Decidability

Space constraints preclude the inclusion in this book of a full proof of decidability for F_omega--i.e., a typechecking algorithm and proofs of its soundness, completeness, and termination--but almost all the required ideas are already familiar from the minimal typing algorithm for System F_omega in Chapter 28.

We begin by observing that the kinding relation is decidable (since its rules are syntax directed). This is no surprise, since we have seen that kinding is essentially a copy of the simply typed lambda-calculus "one level up." This