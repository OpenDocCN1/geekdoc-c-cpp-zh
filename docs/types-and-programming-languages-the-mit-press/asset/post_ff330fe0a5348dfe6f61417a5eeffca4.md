
Syntax
 t ::= x variable
 \lambda x:T. t abstraction
 t t application
 \lambda X[K]. t type abstraction
 t [T] type application

 v ::= \lambda x:T. t abstraction value
 \lambda X[K]. t type abstraction value

 T ::= X type variable
 T -> T type of functions
 \forall X[K]. T universal type
 \lambda X:K. T operator abstraction
 T T operator application

 \Gamma ::= \emptyset empty context
 \Gamma, x:T term variable binding
 \Gamma, X:K type variable binding

 K ::= * kind of proper types
 K => K kind of operators

 Evaluation
 t_1 -> t_1'
 t_1 t_2 -> t_1' t_2 (E-APP1)
 t_2 -> t_2'
 v_1 t_2 -> v_1 t_2' (E-APP2)
 (\lambda X:T_1. t_{12}) v_2 -> [X -> v_2]t_{12} (E-APPABS)
 t_1 -> t_1'
 t_1 [T_2] -> t_1' [T_2] (E-TAPP)
 (\lambda X[K_1]. t_{12}) [T_2] -> [X -> T_2]t_{12} (E-TAPPTABS)

 Kinding
 X :: K \in \Gamma
 \Gamma |- X :: K (K-TVAR)
 \Gamma |- X :: K
 ...
 (K-ABS)
 ...
 (K-APP)
 ...
 (K-ARROW)
 ...
 (K-ALL)
 continued...

Figure 30-1: Higher-order polymorphic lambda-calculus ($F_\omega$)

## 30.2 Example

We will see an extended example of programming using abstractions ranging over type operators in Chapter 32. Here is a much smaller one. Recall the encoding of abstract data types in terms of existentials from §24.2. Suppose now that we want to implement an ADT of pairs, in the same way as we earlier implemented ADTs of types like counters. This ADT should

| Type equivalence | Typing |
|---|---|
| T ≡ T (Q-REFL) | [ ] ⊢ t : T |
| T ≡ S / S ≡ T (Q-SYM) | x:T ∈ Γ / Γ ⊢ x : T (T-VAR) |
| S ≡ U U ≡ T / S ≡ T (Q-TRANS) | Γ ⊢ t1 : * ... Γ ⊢ λx:T1. t1 : T1 → T2 (T-ABS) |
| S1 ≡ T1 S2 ≡ T2 / S1 → S2 ≡ T1 → T2 (Q-ARROW) | Γ ⊢ t1 : T11 → T12 Γ ⊢ t2 : T11 / Γ ⊢ t1 t2 : T12 (T-APP) |
| S2 ≡ T2 / ∀X::K1. S2 ≡ ∀X::K1. T2 (Q-ALL) | Γ, X::K1 ⊢ t2 : T2 / Γ ⊢ ΛX::K1. t2 : ∀X::K1. T2 (T-TABS) |
| ∀X::K1. S2 ≡ ∀X::K1. T2 / S2 ≡ T2 (Q-ABS) | Γ ⊢ t1 : ∀X::K11. T12 / Γ ⊢ t1 T2 : [X → T2]T12 (T-TAPP) |
| S1 ≡ T1 S2 ≡ T2 / S1 S2 ≡ T1 T2 (Q-APP) | Γ ⊢ t : S S ≡ T / Γ ⊢ t : * (T-EQ) |
| (∀X::K11. T12) T2 ≡ [X → T2]T12 (Q-APPABS) | Γ ⊢ t : T |

Figure 30-1: Higher-order polymorphic lambda-calculus (F_ω), continued

provide operations for building pairs and taking them apart. Moreover, we would like these operations to be polymorphic, so that we can use them to build and use pairs of elements from any types S and T. That is, the abstract type that we provide should not be a proper type, but rather an abstract type constructor (or operator). It should be abstract in the same sense as the earlier ADTs: for each S and T, the pair operation should take an element of S and one of T and return an element of Pair S T, while fst and snd should take a Pair S T and return, respectively, an S or a T, and these facts should be all that a client of our abstraction knows about it. From these requirements, we can read off the signature that we want our pair ADT to present to the world:

```
PairSig = {EqPair:=*=>*=>*,
           (pair: ∀X. ∀Y. X→Y→(Pair X Y),
           fst: ∀X. ∀Y. (Pair X Y)→X,
           snd: ∀X. ∀Y. (Pair X Y→Y)};
```

**New syntactic forms**
T ::= ...
{∃X::K, T} existential type

**New evaluation rules**
let {X,x} = (<*t11, v12> as T1) in t2 -> [X -> T11][x -> v12]t2 (E-UNPACKPACK)
t12 -> t'12
{*t11, t12} as T1 -> {*t11, t'12} as T1 (E-PACK)
{*T11, t12} as T1 -> ...

**New kinding rules**
Γ, X::K1 |- T2 : *
(K-SOME)
Γ |- {∃X::K1, T2} : *

**New type equivalence rules**
S2 ≡ T2
{∃X::K1, S2} ≡ {∃X::K1, T2}
(Q-SOME)
S ≡ T

**New typing rules**
Γ |- t2 : T2
Γ |- t : T
Γ |- {∃X::K1, T2} : *
(T-PACK)
Γ |- {*U,t2} as {∃X::K1, T2}
: {∃X::K1, T2}
Γ |- t1 : {∃X::K1, T12}
Γ, X::K11, x:T12 |- t2 : T2
(T-UNPACK)
Γ |- let {X,x}=t1 in t2 : T2

Figure 30-2: Higher-order existential types

That is, an implementation of pairs should provide a type operator Pair plus polymorphic functions pair, fst, and snd of the given types.

Here is one way of building a package with this type:

```
pairADT =
{*∀X. ∀Y. ∀R. (X→Y→R) → R,
{pair = ∀X. ∀Y. ∀x:X. ∀y:Y. p x y,
∀R. ∀p:X→Y→R. p x y,
fst = ∀X. ∀Y. ∀p: ∀R. (X→Y→R) → R.
p [X] (∀x:X. ∀y:Y. x),
snd = ∀X. ∀Y. ∀p: ∀R. (X→Y→R) → R.
p [Y] (∀x:X. ∀y:Y. y)} as PairSig;
```

- pairADT : PairSig

The hidden representation type is the operator ∀X. ∀Y. ∀R. (X→Y→R) → R that we have used before (§23.4) to represent pairs. The components pair, fst, and snd of the body are appropriate polymorphic functions.

Having defined pairADT, we can unpack it in the usual way.

```
let {Pair, pair} = pairADT
in pair.fst [Nat] [Bool] (pair.pair [Nat] [Bool] 5 true);
```

- S : Nat

## 30.3 Properties

We now turn to establishing the basic properties of F_ω—in particular the usual preservation and progress theorems. The ideas behind these proofs are similar to what we’ve seen before, but we need to proceed carefully because we are now dealing with a somewhat larger and more complicated system. In particular, it will require some work to analyze the structure of the type equivalence relation. To shorten the proofs, we treat only the universal part of F_ω, the system defined in Figure 30-1. Extending the arguments to cover existential types is straightforward.

### Basic Properties

We begin with some simple properties that will be needed later.

- **30.3.1 LEMMA [STRENGTHENING]:** If Γ, x:S, Δ ⊢ T :: K, then Γ, Δ ⊢ T :: K.

*Proof:* The kinding relation does not refer to term variable bindings.

For the sake of variety, let us prove permutation and weakening for F_ω together, rather than one after the other as we have done previously.

- **30.3.2 LEMMA [PERMUTATION AND WEAKENING]:** Suppose we have contexts Γ and Δ such that Δ is a well-formed permutation of Γ, Σ for some context Σ—that is, Δ is a permutation of an extension of Γ.

1. If Γ ⊢ T :: K, then Δ ⊢ T :: K.
2. If Γ ⊢ t : T, then Δ ⊢ t : T.

*Proof:* Straightforward induction on derivations.

- **30.3.3 LEMMA [TERM SUBSTITUTION]:** If Γ, x:S, Δ ⊢ t : T and Γ ⊢ s : S, then Γ, Δ ⊢ [x → s]t : T.

*Proof:* By induction on derivations. (EXERCISE [*] Where is Lemma 30.3.1 used? What about Lemma 30.3.2?)

- **30.3.4 LEMMA [TYPE SUBSTITUTION]:**

1. If Γ, Y:J, Δ ⊢ T :: K and Γ ⊢ S :: J, then Γ, [Y → S]Δ ⊢ [Y → S]T :: K.
2. If T ≡ U, then [Y → S]T ≡ [Y → S]U.

Figure 30-3: Parallel reduction on types

T => T (QR-REFL)

S1 => T1   S2 => T2
------------------- (QR-ARROW)
S1 => S2 => T1 => T2

S2 => T2
------------------- (QR-ALL)
∀X::K1. S2 => ∀X::K1. T2

S2 => T2 (QR-ABS)
λX::K1. S2 => λX::K1. T2

S1 => T1   S2 => T2 (QR-APP)
S1 => S2 => T1 => T2

S12 => T12   S2 => T2 (QR-APPABS)
(λX::K11. S12) S2 => [X → T2]T12

3. If Γ, Y :: J, Δ ⊢ t : T and Γ ⊢ S :: J, then Γ, [Y → S]Δ ⊢ [Y → S]t : [Y → S]T.

Proof: Straightforward induction on derivations, using weakening (Lemma 30.3.2) for the K-TVAR, and T-VAR cases. For the Q-APPABS case, we also need the observation that [X → [Y → S]T2]([Y → S]T12) is the same thing as [Y → S]([X → T2]T12).

### Type Equivalence and Reduction

For establishing the properties of typing in F_ω, it is convenient to use a directed variant of the type equivalence relation, called parallel reduction (see Figure 30-3). The differences from type equivalence are that the rules of symmetry and transitivity are dropped, and that the QR-APPABS rule allows reductions in the subphrases of the redex. Dropping symmetry gives the reduction relation a more “computational” feel, with (λX:K11. T12) T2 reducing to [X → T2]T12, but not the other way around; this directness makes the reduction easier to analyze, e.g., in the proof of Lemma 30.3.12 below. Dropping transitivity and allowing reduction of the components at the same time as reducing a lambda-redex are technicalities: we make these changes to obtain a relation with the single-step diamond property stated in Lemma 30.3.8 below. A key property of the parallel reduction relation is that its transitive and symmetric closure, written ⇒*, coincides with type equivalence.

**30.3.5 LEMMA:** S ≡ T iff S ⇒* T.

Proof: The (⇒) direction is obvious. For the (⇐) direction, the only difficulty is the fact that a type equivalence derivation may use instances of Q-SYMM and Q-TRANS at arbitrary points, while the definition of the ⇒* relation permits
