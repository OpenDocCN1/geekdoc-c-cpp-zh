⊢ V <: Top

Exposure

X:<: T ∈ Γ   Γ ⊢ T ⇑ T'
--------------------------- (XA-PROMOTE)
Γ ⊢ X ⇑ T'

Γ ⊢ T ⇑ T'

T is not a type variable
--------------------------- (XA-OTHER)
Γ ⊢ T ⇑ T

Figure 28-1: Exposure Algorithm for F<:.

X, which is not an arrow type. In order to find the minimal type of the whole application, we need to find the smallest arrow type that y possesses--i.e., the minimal arrow type that is a supertype of the type variable X. Not too surprisingly, we can find this type by promoting the minimal type of y until it becomes something other than a type variable.

Formally, we write Γ ⊢ S ⇑ T (pronounced "S exposes to T under Γ") to mean "T is the least nonvariable supertype of S." Exposure is defined by repeated promotion of variables, as shown in Figure 28-1.

It is easy to see that these rules define a total function. Moreover, the result of exposing a type is always the least supertype that has some shape other than a variable. For example, if Γ = X<:Top; Y<:Nat--Nat, Z<:Y; W<:Z, then:

```
Γ ⊢ Top ⇑ Top      Γ ⊢ Y ⇑ Nat--Nat      Γ ⊢ W ⇑ Nat--Nat
Γ ⊢ X ⇑ Top        Γ ⊢ Z ⇑ Nat--Nat
```

The essential properties of exposure can be summarized as follows.

# 28.1.1 LEMMA [EXPOSURE]: Suppose Γ ⊢ S ⇑ T. Then:

+   1. Γ ⊢ S <: T.
+   2. If Γ ⊢ S <: U and U is not a variable, then Γ ⊢ T <: U.

Proof: Part (1) goes by induction on a derivation of Γ ⊢ S ⇑ T, part (2) by induction on a derivation of Γ ⊢ S <: U.

# 28.2 Minimal Typing

The algorithm for calculating minimal types is now built along the same lines as the one for the simply typed lambda-calculus with subtyping, with one additional twist: when we typecheck an application, we calculate the minimal type of the left-hand side and then expose this type to obtain an arrow type, as