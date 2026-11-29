**New syntactic forms**
T ::= ...
{∃X::K|, T} existential type

**New evaluation rules**
let {X,x}=(<*t11,v12> as T1) in t2
— | X=T11 | X=v12 | T2
(E-UNPACKPACK)
t12 — t'12
{*t11,t12} as T1
{*t11,t'12} as T1
(E-PACK)
— {*T11,t12} as T1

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

# Figure 30-2: Higher-order existential types

That is, an implementation of pairs should provide a type operator Pair plus polymorphic functions pair, fst, and snd of the given types.

Here is one way of building a package with this type:

```
pairADT =
{*∀X. ∀Y. ∀R. (X→Y→R) → R,
{pair = ∀X. ∀Y. ∀X:X. ∀Y:Y. p x y,
∀R. ∀p:X→Y→R. p x y,
fst = ∀X. ∀Y. ∀p: ∀R. (X→Y→R) → R.
p [X] (∀X:X. ∀Y:Y. x),
snd = ∀X. ∀Y. ∀p: ∀R. (X→Y→R) → R.
p [Y] (∀X:X. ∀Y:Y. y)} as PairSig;
```

+   • pairADT : PairSig

The hidden representation type is the operator ∀X. ∀Y. ∀R. (X→Y→R) → R that we have used before (§23.4) to represent pairs. The components pair, fst, and snd of the body are appropriate polymorphic functions.

Having defined pairADT, we can unpack it in the usual way.

```
let {Pair,pair}=pairADT
in pair.fst [Nat] [Bool] (pair.pair [Nat] [Bool] 5 true);
```

+   • S : Nat