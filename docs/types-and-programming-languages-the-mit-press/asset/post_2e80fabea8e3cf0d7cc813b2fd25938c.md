
```
SZero = ∀X:<:Top. ∀S:<:X. ∀Z:<:X. (X→S) → Z → Z;
```

Although SZero has almost the same form as SNat, it says something much stronger about the behavior of its elements, since it promises that its final result will be an element of Z, not just of X. In fact, there is just one way that this can happen—namely by yielding the argument z itself. In other words, the value

```
szero = λX. ∀S:<:X. ∀Z:<:X. λs:X→S. λz:Z. z;
```

- szero : SZero

is the only inhabitant of the type SZero (in the sense that every other element of SZero behaves the same as szero). Since SZero is a subtype of SNat, we also have szero : SNat.

On the other hand, the similar type

```
SPos = ∀X:<:Top. ∀S:<:X. ∀Z:<:X. (X→S) → Z → S;
```

has more inhabitants; for example,

```
sone = λX. ∀S:<:X. ∀Z:<:X. λs:X→S. λz:Z. s z;
stwo = λX. ∀S:<:X. ∀Z:<:X. ∀s:X→S. ∀z:Z. s (s z);
sthree = λX. ∀S:<:X. ∀Z:<:X. ∀s:X→S. ∀z:Z. s (s (s z));
```

and so on. Indeed, SPos is inhabited by all the elements of SNat except szero.

We can similarly refine the typings of operations defined on Church numerals. For example, the type system can be used to check that the successor function always returns a positive number:

```
ssucc = λn:SNat.
    λX. ∀S:<:X. ∀Z:<:X. ∀s:X→S. ∀z:Z.
    s (n [X] [S] [Z] s z);
```

- ssucc : SNat → SPos

Similarly, by refining the types of its parameters, we can write the function plusp in such a way that the typechecker gives it the type SPos→SPos→SPos.

```
splusp = λn:SPos. ∀m:SPos.
    λX. ∀S:<:X. ∀z:X. ∀s:X→S. ∀z:Z.
    n [X] [S] [S] s (m [X] [S] [Z] s z);
```

- splusp : SPos → SPos → SPos

### 26.3.4 EXERCISE [**]. Write another variant of plus, identical to the one above except for type annotations, that has type SZero→SZero→SZero. Write one with type SPos→SNat→SPos. □

The previous example and exercise raise an interesting point. Clearly, we don't want to write several different versions of plus with different names and then have to decide which to apply based on the expected types of its arguments: we want to have a single version of plus whose type contains all these possibilities—something like

```
plus : SZero->SZero->SZero
     | SNat->SPos->SPos
     ^ SPos->SNat->SPos
     ^ SNat->SNat->SNat
```

where t : S ∧ T means "t has both type S and type T." The desire to support this kind of overloading led to the study of systems combining intersection types (§15.7) with bounded quantification. See Pierce (1997b).

### 26.3.5 EXERCISE (RECOMMENDED, ★★): Following the model of SNat and friends, generalize the type CBool of Church booleans (§23.4) to a type SBool and two subtypes STrue and SFalse. Write a function nott with type SFalse->STrue and a similar one nottf with type STrue->SFalse.

### 26.3.6 EXERCISE [★ •→]: We observed in the introduction to this chapter that subtyping and polymorphism can be combined in a more straightforward and orthogonal way than is done in Fc. We start with System F (perhaps enriched with records, etc.) and add a subtype relation (as in the simply typed lambda-calculus with subtyping) but leave quantification unbounded. The only extension to the subtype relation is a covariant subtyping rule for the bodies of ordinary quantifiers:

```
S <: T
-------
∀X.S <: ∀X.T
```

Which examples in this chapter can be formulated in this simpler system? □

## 26.4 Safety

The type preservation property can be established quite directly for both the kernel and full variants of Fc. We give proofs in detail here for kernel Fc; the argument for full Fc is very similar. When we consider subtyping and typechecking algorithms in Chapter 28, however, the two variants will turn out to be more different than the basic arguments in this chapter might suggest. We will find many points where the full system is much more complex to analyze than the kernel system, or indeed where the full system lacks useful properties (including decidable typechecking!) enjoyed by the kernel system.

We begin with some preliminary technical facts about the typing and subtype relations. Their proofs proceed by routine induction on derivations.

### 26.4.1 LEMMA [PERMUTATION]: Suppose that Γ is a well-formed context and that Δ is a permutation of Γ—that is, Δ has the same bindings as Γ, and their ordering in Δ preserves the scopes of type variables from Γ, in the sense that, if one binding in Γ introduces a type variable that is mentioned in another binding further to the right, then these bindings appear in the same order in Δ.

1. If Γ ⊢ t : T, then Δ ⊢ t : T.
2. If Γ ⊢ S <: T, then Δ ⊢ S <: T.

### 26.4.2 LEMMA [WEAKENING]:

1. If Γ ⊢ t : T and Γ, x:U is well formed, then Γ, x:U ⊢ t : T.
2. If Γ ⊢ t : T and Γ, X<:U is well formed, then Γ, X<:U ⊢ t : T.
3. If Γ ⊢ S <: T and Γ, x:U is well formed, then Γ, x:U ⊢ S <: T.
4. If Γ ⊢ S <: T and Γ, X<:U is well formed, then Γ, X<:U ⊢ S <: T.

### 26.4.3 EXERCISE [*]: Where does the proof of weakening rely on permutation?

### 26.4.4 LEMMA [STRENGTHENING FOR TERM VARIABLES IN SUBTYPING DERIVATIONS]: If Γ, x:T, Δ ⊢ S <: T, then Γ, Δ ⊢ S <: T.

Proof: Obvious: typing assumptions play no role in subtype derivations.

As usual, the proof of type preservation relies on several lemmas relating substitution with the typing and subtype relations.

### 26.4.5 LEMMA [NARROWING]:

1. If Γ, X<:Q, Δ ⊢ S <: T and Γ ⊢ P <: Q, then Γ, X<:P, Δ ⊢ S <: T.
2. If Γ, X<:Q, Δ ⊢ t : T and Γ ⊢ P <: Q, then Γ, X<:P, Δ ⊢ t : T.

These properties are often called narrowing because they involve restricting (narrowing) the range of the variable X.

Proof: EXERCISE [*].

Next, we have the usual lemma relating substitution and the typing relation.

### 26.4.6 LEMMA [SUBSTITUTION PRESERVES TYPING]: If Γ, x:Q, Δ ⊢ t : T and Γ ⊢ q : Q, then Γ, Δ ⊢ [x→q]t : T.

Proof: Induction on a derivation of Γ, X <: Q, Δ ⊢ t : T, using the properties above.

Since we may substitute types for type variables during reduction, we also need a lemma relating type substitution and typing. The proof of this lemma (specifically, the T-SUB case) depends on a new lemma relating substitution and subtyping.

### 26.4.7 DEFINITION: We write [X -> S]Γ for the context obtained by substituting S for X in the right-hand sides of all of the bindings in Γ.

### 26.4.8 LEMMA [TYPE SUBSTITUTION PRESERVES SUBTYPING]: If Γ, X <: Q, Δ ⊢ S <: T and Γ ⊢ P <: Q, then Γ, [X ↦ P]Δ ⊢ [X ↦ P]S <: [X ↦ P]T.

Note that we need to substitute for X only in the part of the environment that *follows* the binding of X, since our conventions about scoping require that the types to the left of the binding of X do not contain X.

Proof: By induction on a derivation of Γ, X <: Q, Δ ⊢ S <: T. The only interesting cases are the last two: Case S-TVAR: S = Y <: Y ∈ (Γ, X <: Q, Δ)

There are two subcases to consider. If Y ≠ X, then the result is immediate from S-TVAR. On the other hand, if Y = X, then we have T = Q and [X ↦ P]S = Q, so the result follows by S-REFL.

Case S-ALL: S = ∀Z <: U_1.S_2   T = ∀Z <: U_1.T_2   Γ, X <: Q, Δ ⊢ Z <: U_1 ⊢ S_2 <: T_2

By the induction hypothesis, Γ, [X ↦ P]Δ ⊢ Z <: [X ↦ P]U_1 ⊢ [X ↦ P]S_2 <: [X ↦ P]T_2. By S-ALL, Γ, [X ↦ P]Δ ⊢ ∀Z <: [X ↦ P]U_1.[X ↦ P]S_2 <: ∀Z <: [X ↦ P]U_1.[X ↦ P]T_2, that is, Γ, [X ↦ P]Δ ⊢ [X ↦ P](∀Z <: U_1.S_2) <: [X ↦ P](∀Z <: U_1.T_2), as required.

A similar lemma relates type substitution and typing.

### 26.4.9 LEMMA [TYPE SUBSTITUTION PRESERVES TYPING]: If Γ, X <: Q, Δ ⊢ t : T and Γ ⊢ P <: Q, then Γ, [X ↦ P]Δ ⊢ [X ↦ P]t : [X ↦ P]T.

Proof: By induction on a derivation of Γ, X <: Q, Δ ⊢ t : T. We give just the interesting cases.

Case T-TAPP: t = t_1 [T_2]   Γ, X <: Q, Δ ⊢ t_1 : ∀Z <: T_{11}.T_{12}   T = [Z ↦ T_{12}]T_2

By the induction hypothesis, Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 : [X ↦ P](∀Z <: T_{11}.T_{12}), i.e., Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 : ∀Z <: T_{11}.[X ↦ P]T_{12}. By T-TAPP, Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 [[X ↦ P]T_2] : ([Z ↦ [X ↦ P]T_2]([X ↦ P]T_{12}), i.e., Γ, [X ↦ P]Δ ⊢ [X ↦ P]t_1 [T_2] : [X ↦ P]([Z ↦ T_2]T_{12}).
